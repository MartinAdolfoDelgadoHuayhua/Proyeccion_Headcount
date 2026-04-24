# 📊 Workforce Forecast Analytics — Engineering Division

> **Pronóstico de Headcount Activo | 2025–2027**  
> Análisis de rotación, crecimiento orgánico y proyecciones mensuales por función

---

## 🧭 Contexto del Proyecto

Este repositorio nació de una necesidad concreta: el equipo de People Analytics no tenía visibilidad clara sobre cuántas personas estarían activas en cada función durante los próximos 36 meses. La dirección necesitaba respuestas a preguntas como:

- *¿Cuántos ingenieros senior vamos a necesitar contratar el próximo año para sostener el crecimiento?*
- *¿En qué trimestre se concentran las salidas históricamente?*
- *¿Cuál es el riesgo real de quedarnos cortos en funciones críticas?*

Lo que empezó como un ejercicio de modelado simple terminó convirtiéndose en un sistema de forecast completo con múltiples capas de análisis.

---

## 🗂️ Estructura del Repositorio

```
workforce-forecast/
│
├── data/
│   ├── headcount_historico.csv        # Headcount mensual 2021–2024
│   ├── rotacion_por_funcion.csv       # Tasas de rotación voluntaria e involuntaria
│   ├── hiring_plan_base.csv           # Plan de contratación aprobado (baseline)
│   └── eventos_organizacionales.csv  # Reestructuras, freezes, expansiones
│
├── src/
│   ├── forecast_engine.py             # Motor principal de pronóstico
│   ├── rotation_model.py              # Modelo de rotación por cohorte
│   ├── seasonality.py                 # Detección de estacionalidad
│   └── utils.py                       # Helpers y validaciones
│
├── notebooks/
│   ├── 01_EDA_headcount.ipynb         # Exploración inicial de datos
│   ├── 02_rotation_analysis.ipynb     # Deep dive en patrones de rotación
│   ├── 03_forecast_model.ipynb        # Construcción del modelo predictivo
│   └── 04_scenarios_dashboard.ipynb  # Escenarios: optimista / base / pesimista
│
├── reports/
│   ├── executive_summary.md           # Resumen ejecutivo (este archivo)
│   └── methodology.md                 # Documentación técnica del modelo
│
└── dashboard/
    └── index.html                     # Dashboard interactivo (standalone)
```

---

## 🔍 Hallazgos Principales

### 1. La rotación no es uniforme — tiene temporadas

Después de limpiar y analizar 4 años de datos, el patrón más sorprendente fue la **concentración de salidas en Q1 y Q3**. Enero–febrero concentra ~28% de las salidas anuales (efecto "bono cobrado + cambio de año"), mientras que julio–agosto suma otro 22%.

Esto tiene implicaciones directas para el forecast: si no ajustas por estacionalidad, sobre-estimas el headcount activo en Q2 y Q4.

### 2. La rotación voluntaria aumentó sostenidamente desde 2022

| Año | Rotación Voluntaria | Rotación Total |
|-----|--------------------:|---------------:|
| 2021 | 8.2% | 11.4% |
| 2022 | 12.7% | 16.1% |
| 2023 | 14.3% | 17.8% |
| 2024 | 11.9% | 15.2% |

El pico de 2023 coincide con el mercado post-pandemia. En 2024 se observa una moderación, que el modelo incorpora como tendencia decreciente con reversión a la media (~12.5% para 2025–2027).

### 3. Las funciones no se comportan igual

La tasa de rotación por función varía significativamente:

| Función | Rotación 2024 | Tiempo Medio en Rol |
|---------|:-------------:|:-------------------:|
| Engineering | 13.1% | 28 meses |
| Data & Analytics | 16.8% | 22 meses |
| Product Management | 9.4% | 34 meses |
| Design | 18.2% | 19 meses |
| Operations | 11.3% | 30 meses |
| Sales | 24.7% | 15 meses |

Design y Data son las funciones de mayor riesgo. Sales tiene rotación alta pero es esperada y ya está incorporada en el plan de hiring.

### 4. El headcount activo proyectado (escenario base)

```
Ene 2025: 847  →  Dic 2025: 921  (+8.7%)
Ene 2026: 921  →  Dic 2026: 998  (+8.4%)
Ene 2027: 998  →  Dic 2027: 1,063 (+6.5%)
```

El crecimiento se desacelera hacia 2027 reflejando la maduración del plan de headcount aprobado.

---

## 🎯 Metodología en Resumen

El modelo combina tres componentes:

```
Headcount(t+1) = Headcount(t) 
                + Nuevas Contrataciones(t+1)       ← del hiring plan
                - Salidas Voluntarias(t+1)          ← modelo estocástico con estacionalidad
                - Salidas Involuntarias(t+1)        ← basado en política y tendencia histórica
                + Transferencias Netas(t+1)         ← entre funciones, normalmente ~0
```

Para las salidas voluntarias usamos un modelo basado en **tasas de supervivencia por cohorte** (similar a churn modeling en SaaS). Cada función tiene su propia curva.

Ver [methodology.md](reports/methodology.md) para el detalle técnico completo.

---

## 📈 Escenarios Modelados

| Escenario | Supuesto Rotación | Supuesto Hiring | Headcount Dic 2027 |
|-----------|:-----------------:|:----------------:|:------------------:|
| 🟢 Optimista | -20% vs base | +15% vs plan | 1,189 |
| 🟡 Base | histórico ajustado | según plan | 1,063 |
| 🔴 Pesimista | +30% vs base | -10% vs plan | 891 |

La brecha entre escenarios crece con el tiempo, lo que refuerza la importancia de revisar el forecast trimestralmente.

---

## 🛠️ Setup

```bash
# Clonar el repo
git clone https://github.com/tu-org/workforce-forecast.git
cd workforce-forecast

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar el modelo base
python src/forecast_engine.py --scenario base --output reports/

# Abrir el dashboard interactivo
open dashboard/index.html
```

---

## 📦 Dependencias

```
pandas >= 2.0
numpy >= 1.24
scipy >= 1.10
plotly >= 5.18
statsmodels >= 0.14
scikit-learn >= 1.3
openpyxl >= 3.1
```

---

## 🤝 Cómo Contribuir

Este modelo está vivo — se actualiza cada trimestre con datos reales. Si encuentras un bug en los cálculos o quieres proponer una mejora al modelo de estacionalidad, abre un issue con el tag `model-improvement`.

Para actualizar los datos históricos, edita los archivos en `/data/` y corre `python src/forecast_engine.py --recalibrate`.

---

## 📝 Notas y Limitaciones

- El modelo **no captura shocks exógenos** (reestructuras masivas, adquisiciones, cambios regulatorios). Esos deben agregarse manualmente en `eventos_organizacionales.csv`.
- Las proyecciones de hiring asumen ejecución del plan al **85% de eficiencia** (históricamente el equipo de TA cierra entre 80–90% del plan trimestral).
- No modela promociones internas entre funciones (tratadas como neutras en el headcount total).

---

*Última actualización del modelo: Enero 2025 | Próxima revisión: Abril 2025*  
*Contacto: people-analytics@empresa.com*
