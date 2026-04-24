# Documentación Técnica del Modelo de Forecast

## Metodología de Proyección de Headcount Activo

**Versión:** 1.2  
**Última actualización:** Enero 2025  
**Autores:** People Analytics Team

---

## 1. Arquitectura General del Modelo

El modelo de forecast de headcount combina tres componentes metodológicos distintos que operan en capas:

```
┌─────────────────────────────────────────────────────────────┐
│                    MODELO DE FORECAST                       │
├──────────────────┬──────────────────┬───────────────────────┤
│  COMPONENTE 1    │   COMPONENTE 2   │     COMPONENTE 3      │
│                  │                  │                       │
│  Modelo Base     │  Estacionalidad  │   Monte Carlo         │
│  Determinístico  │  (ajuste mensual)│  (incertidumbre)      │
│                  │                  │                       │
│  → Proyección    │  → Distribución  │  → Intervalos de      │
│    puntual       │    dentro del    │    confianza          │
│                  │    año           │    (p10–p90)          │
└──────────────────┴──────────────────┴───────────────────────┘
```

La ecuación fundamental del modelo es:

```
HC(t+1) = HC(t) + H(t+1) - EV(t+1) - EI(t+1) ± T(t+1)

donde:
  HC(t)   = Headcount al inicio del mes t
  H(t+1)  = Nuevas contrataciones en el mes (del plan de hiring × eficiencia TA)
  EV(t+1) = Salidas voluntarias (modelo estocástico con estacionalidad)
  EI(t+1) = Salidas involuntarias (tasa histórica estable)
  T(t+1)  = Transferencias netas entre funciones (≈0 en el modelo base)
```

---

## 2. Modelado de Rotación Voluntaria

### 2.1 Fundamento de la Aproximación

La rotación voluntaria es el componente de mayor incertidumbre en el modelo. A diferencia de las contrataciones (que siguen un plan) o las salidas involuntarias (que son relativamente estables), la rotación voluntaria responde a condiciones del mercado laboral que son difíciles de predecir.

Nuestra aproximación usa tres capas de ajuste:

**Capa 1 — Tasa base anual por función**  
Derivada del promedio ponderado de los últimos 3 años (2022-2024), dando más peso a los años más recientes. Esto captura la "nueva normalidad" post-2022 sin sobre-pesar el pico atípico de 2023.

**Capa 2 — Conversión a tasa mensual**  
NO dividimos simplemente entre 12. Usamos la transformación exponencial:

```
tasa_mensual = 1 - (1 - tasa_anual)^(1/12)
```

Esta conversión es matemáticamente correcta para tasas de "hazard" constantes. La división simple por 12 es una aproximación aceptable solo cuando las tasas son muy pequeñas (<5%).

**Capa 3 — Ajuste por estacionalidad**  
Multiplicamos la tasa mensual base por un índice de estacionalidad calibrado con 4 años de datos históricos. Los índices suman 12.0 (media = 1.0) para preservar la tasa anual total.

### 2.2 Calibración de los Índices de Estacionalidad

Los índices se calcularon usando descomposición STL (Seasonal-Trend decomposition using LOESS) sobre la serie mensual de salidas voluntarias 2021-2024. El período de estacionalidad se fijó en 12 meses.

Hallazgos relevantes:
- **Enero** es el mes de mayor riesgo (índice 1.42). La hipótesis más soportada por los datos de exit surveys: los empleados que pensaban irse esperaron cobrar el bono de diciembre.
- **Noviembre** es el mes de menor riesgo (índice 0.74). La gente no quiere cambiar de trabajo justo antes de las fiestas y a pocos meses de potencial bono.
- El patrón es estable across funciones (correlación >0.85 entre funciones), lo que sugiere un efecto cultural/de mercado más que específico de la empresa.

### 2.3 Curvas de Supervivencia por Cohorte

El módulo `rotation_model.py` implementa un modelo complementario basado en curvas de supervivencia de Weibull. Este modelo es más granular porque captura la variación de la rotación según el tenure del empleado.

La función de hazard de Weibull es:
```
h(t) = (k/λ) × (t/λ)^(k-1)
```

Con el "período de luna de miel" (primeros N meses con riesgo reducido) aplicado como:
```
h_adj(t) = h(t) × [0.30 + 0.70 × (t/honeymoon_months)]  para t ≤ honeymoon_months
```

Los parámetros por función fueron calibrados mediante Maximum Likelihood Estimation sobre datos de tenure de empleados que salieron entre 2021-2024 (N=847 salidas voluntarias con fecha de ingreso conocida).

---

## 3. Modelado del Plan de Hiring

### 3.1 Eficiencia del Equipo de TA

Históricamente, el equipo de Talent Acquisition cierra entre el 80% y el 93% del plan de headcount aprobado por trimestre. Usamos una eficiencia promedio del 85% aplicada uniformemente.

La variabilidad se captura en el modelo Monte Carlo: la eficiencia de cada mes se muestrea de una distribución Normal(μ=0.85, σ=0.08) truncada en [0.60, 1.10].

### 3.2 Extrapolación del Plan 2026-2027

El plan de headcount aprobado formalmente cubre solo H1 2025. Para los períodos posteriores:
- H2 2025: extrapolado asumiendo continuación del ritmo de H1 con ajuste estacional
- 2026: Plan base incrementa 8% vs 2025 (en línea con el budget de headcount comunicado)
- 2027: Incremento de 6% vs 2026 (refleja desaceleración esperada hacia "steady state")

**Nota importante:** Estos números deben actualizarse cuando se apruebe el presupuesto anual correspondiente.

---

## 4. Escenarios

| Parámetro | Optimista | Base | Pesimista |
|-----------|:---------:|:----:|:---------:|
| Rotación voluntaria | -20% vs base | Base histórica | +30% vs base |
| Eficiencia de TA | ×1.05 vs base | ×1.00 | ×0.90 |
| Descripción | Mercado laboral enfriado, pipeline de hiring fuerte | Continuación de tendencias 2024 | Recalentamiento del mercado de talento |

El escenario pesimista (+30% rotación) está calibrado para representar un regreso al nivel pico de 2023, que fue el peor año en nuestra historia reciente.

---

## 5. Intervalos de Confianza (Monte Carlo)

El modelo corre 10,000 simulaciones con:

1. **Rotación muestreada de distribución Beta**: parametrizada para que la media sea la tasa base y el desvío estándar refleje la variabilidad año-a-año observada (típicamente 2-4 puntos porcentuales).

2. **Eficiencia de hiring muestreada de Normal truncada**: media 0.85, desvío 0.08, truncada en [0.60, 1.10].

Los percentiles reportados son p10, p25, p50 (mediana), p75 y p90. Para decisiones de planning, recomendamos usar el p25 como caso base conservador y el p75 como "plan de contingencia de hiring".

---

## 6. Limitaciones Conocidas

### 6.1 Lo que el modelo NO captura

- **Shocks exógenos:** Reestructuras masivas, adquisiciones, spin-offs, cambios regulatorios, crisis económicas. Estos deben modelarse por separado en `eventos_organizacionales.csv`.
- **Efecto de promociones internas:** Las personas que se promueven cambian de función pero siguen en la empresa. El modelo trata esto como neutro (HC de origen baja, HC de destino sube en igual cantidad).
- **Variación de rotación por nivel:** Un Senior Engineer tiene patrones de rotación diferentes a un Junior. El modelo usa tasas agregadas por función.
- **Hiring externo vs. interno:** El modelo asume que todos los hires son nuevos ingresos, no traslados internos.

### 6.2 Sesgos conocidos

- El modelo tiende a **subestimar salidas en Q1** en años de crecimiento económico fuerte (cuando el mercado laboral se activa más de lo esperado).
- La eficiencia de TA del 85% puede ser **optimista para funciones especializadas** como Data Science y Engineering Senior, donde el time-to-fill es 30-40% más largo.

---

## 7. Protocolo de Actualización y Calibración

### Frecuencia recomendada

| Actualización | Frecuencia | Responsable |
|---------------|:----------:|-------------|
| Datos de headcount real | Mensual | People Analytics |
| Recalibración de parámetros | Trimestral | People Analytics |
| Revisión de escenarios | Semestral | HR Leadership + Finance |
| Revisión metodológica | Anual | People Analytics + externo |

### Comando de recalibración

```bash
python src/forecast_engine.py --recalibrate --scenario base
```

Esto lee los datos de `/data/headcount_historico.csv` y recalcula los parámetros de rotación usando los últimos 12 meses de datos reales.

---

## 8. Referencias

- Kaplan, E. L., & Meier, P. (1958). Nonparametric estimation from incomplete observations. *JASA*.
- Weibull, W. (1951). A statistical distribution function of wide applicability. *Journal of Applied Mechanics*.
- LinkedIn Workforce Insights (2023). *Global Talent Trends Report*.
- McKinsey Global Institute (2022). *The Great Attrition is making hiring harder. Are you searching the right talent pools?*
- SHRM (2024). *Employee Turnover and Retention: Latest Benchmarks and Best Practices*.
