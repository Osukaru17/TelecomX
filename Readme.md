# 📡 Telecom X — Análisis de Evasión de Clientes (Churn)

Análisis exploratorio de datos (EDA) para identificar los factores que impulsan la cancelación de clientes en **Telecom X LATAM**. Se aplican técnicas de ETL, limpieza, transformación y visualización sobre ~7,043 registros.

> Proyecto desarrollado como parte del [Challenge Data Science LATAM — Alura](https://github.com/ingridcristh/challenge2-data-science-LATAM).

## Tabla de Contenidos

- [Descripción](#descripción)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Tecnologías](#tecnologías)
- [Instalación](#instalación)
- [Uso](#uso)
- [Pipeline de Datos](#pipeline-de-datos)
- [Hallazgos Principales](#hallazgos-principales)
- [Recomendaciones](#recomendaciones)

## Descripción

Telecom X enfrenta una tasa de cancelación (churn) de aproximadamente **26.5%**. Este proyecto realiza un análisis completo del ciclo ETL (Extracción, Transformación y Carga) para:

- Identificar los perfiles de clientes con mayor riesgo de churn
- Analizar la relación entre servicios contratados, tipo de contrato, método de pago y permanencia con la cancelación
- Generar recomendaciones estratégicas basadas en datos para mejorar la retención

## Estructura del Proyecto

```
Challenge_TelecomX_part_1/
├── TelecomX_LATAM.ipynb      # Notebook principal con todo el análisis
├── TelecomX_Data.json         # Dataset fuente (JSON anidado, ~7,043 registros)
├── TelecomX_diccionario.md    # Diccionario de datos (21 variables)
└── README.md                  # Este archivo
```

## Tecnologías

| Herramienta | Versión | Uso |
|-------------|---------|-----|
| Python | 3.10+ | Lenguaje principal |
| Pandas | 2.x | Manipulación de datos, `json_normalize` |
| NumPy | 2.x | Operaciones numéricas |
| Matplotlib | 3.x | Visualizaciones (barras, pie, scatter) |
| Seaborn | 0.13+ | Heatmaps de correlación |

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/<tu-usuario>/Challenge_TelecomX_part_1.git
cd Challenge_TelecomX_part_1

# Crear entorno virtual (recomendado)
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# Instalar dependencias
pip install pandas numpy matplotlib seaborn
```

## Uso

Abre el notebook en VS Code o Jupyter y ejecuta las celdas en orden secuencial:

```bash
jupyter notebook TelecomX_LATAM.ipynb
```

El notebook se conecta directamente a la API para cargar los datos:

```python
url = "https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json"
```

> **Nota:** No es necesario descargar el JSON manualmente. El notebook lo carga desde la URL.

## Pipeline de Datos

El notebook sigue un flujo ETL estructurado en celdas secuenciales:

### 1. Extracción
- Carga desde API con `urllib.request` + `json.loads`
- Aplanamiento del JSON anidado (4 niveles) con `pd.json_normalize()`
- Renombrado de columnas (`customer.gender` → `gender`, `account.Charges.Monthly` → `Charges.Monthly`)

### 2. Exploración
- Inspección de tipos (`df.dtypes`, `df.info()`)
- Verificación de las 21 columnas del diccionario de datos

### 3. Limpieza
- Detección y eliminación de duplicados
- Conversión de `Charges.Total` de `object` → `float64`
- Imputación de NaN con la media

### 4. Transformación
- Columnas `Yes/No` → binarias `1/0` (incluye `No phone service` y `No internet service` → `0`)
- Creación de `Cuentas_Diarias` = `Charges.Monthly / 30`
- Validación de tipos numéricos

### 5. Análisis (EDA)
- Distribución de churn (barras + pie)
- Churn por variables categóricas (Contract, InternetService, PaymentMethod, etc.)
- Matriz de correlación (heatmap)
- Top variables correlacionadas con churn

## Hallazgos Principales

| Factor | Hallazgo |
|--------|----------|
| **Contrato** | Mes a mes tiene la tasa de churn más alta (~42%) |
| **Internet** | Fibra óptica presenta mayor churn que DSL o sin internet |
| **Método de pago** | Cheque electrónico correlaciona con mayor cancelación |
| **Tenure** | Correlación inversa fuerte — clientes nuevos (< 6 meses) son los más vulnerables |
| **Servicios adicionales** | Seguridad online, backup, soporte técnico y protección de dispositivos reducen el churn |
| **Gasto mensual** | Clientes con alto gasto sin servicios adicionales cancelan más |

## Recomendaciones

**Inmediatas (1-3 meses):**
- Incentivos para migrar de contrato mensual a anual
- Bundling de servicios adicionales en paquetes básicos
- Simplificar el proceso de pago automático

**Mediano plazo (3-6 meses):**
- Programa de retención para clientes con tenure < 6 meses
- Seguimiento proactivo en los primeros 90 días
- Desarrollo de modelo predictivo de churn con ML

**Largo plazo (6+ meses):**
- Plataforma digital de self-service mejorada
- Encuestas cualitativas a clientes que cancelaron
- Personalización de ofertas basada en patrones de uso