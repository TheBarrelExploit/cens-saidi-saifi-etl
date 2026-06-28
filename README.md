# Análisis de interrupciones eléctricas CENS 2025

**SAIDI / SAIFI — Tesis de Especialización en Analítica de Datos**

Análisis de ~2.95 millones de registros de interrupciones eléctricas de **CENS**
(Centrales Eléctricas del Norte de Santander), distribuidora colombiana, para el año 2025.
El pipeline calcula los indicadores de calidad del servicio **SAIDI** y **SAIFI** por regional
y por transformador, según la metodología de la CREG.

---

## Estructura del proyecto

```
especializacion_tesis/
├── data/
│   ├── raw/               # Archivos fuente Excel (xlsb/xlsx) — no incluidos en repo
│   └── processed/         # Parquet intermedios y base de datos DuckDB
├── notebooks/
│   ├── 01-extract.ipynb   # Extracción: 12 archivos mensuales → parquet raw
│   ├── 02_transform.ipynb # Transformación: limpieza, 3FN, EDA + figuras
│   └── 03_warehouse.ipynb # Carga: DuckDB, cálculo SAIDI/SAIFI
├── outputs/
│   └── figures/           # Gráficas exportadas (.png)
├── pyproject.toml
└── README.md
```

---

## Instalación

### Requisitos

- Python 3.13+
- [uv](https://docs.astral.sh/uv/) (gestor de paquetes recomendado)

### Pasos

```bash
# Instalar dependencias
uv sync
```

---

## Orden de ejecución

Los notebooks deben ejecutarse en orden estricto:

| Orden | Notebook | Entrada | Salida |
|:-----:|----------|---------|--------|
| 1 | `01-extract.ipynb` | `data/raw/*.xlsb`, `data/raw/*.xlsx` | `data/processed/dataset_raw.parquet`, `data/processed/dataset_wininfo.parquet` |
| 2 | `02_transform.ipynb` | `data/processed/dataset_raw.parquet`, `data/processed/dataset_wininfo.parquet` | Parquets del modelo estrella, `outputs/figures/*.png` |
| 3 | `03_warehouse.ipynb` | Parquets del modelo estrella | `data/cens.duckdb` |

Ejecución interactiva:

```bash
uv run jupyter lab
```

Ejecución en batch (desde la raíz del proyecto):

```bash
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/01-extract.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/02_transform.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/03_warehouse.ipynb
```

> **Prerequisito:** los archivos Excel fuente deben estar en `data/raw/` antes de ejecutar el notebook 01.

---

## Outputs generados

### Figuras (`outputs/figures/`)

| Archivo | Descripción |
|---------|-------------|
| `01_distribucion_duracion.png` | Histograma de duración de interrupciones ≤ 4 h, con mediana marcada |
| `02_interrupciones_por_regional.png` | Frecuencia de interrupciones por regional con etiquetas de valor |
| `03_top10_causas.png` | Top 10 causas de interrupción según clasificación CREG |
| `04_programadas_vs_no_programadas.png` | Proporción de interrupciones programadas vs no programadas |
| `05_duracion_por_regional.png` | Duración promedio y mediana por regional (dos paneles) |
| `06_duracion_por_causa.png` | Duración mediana por causa CREG (mín. 100 registros) |

### Base de datos (`data/cens.duckdb`)

| Tabla / Vista | Filas | Descripción |
|--------------|------:|-------------|
| `fact_interrupcion` | 2,946,695 | Registros de interrupciones (tabla de hechos) |
| `dim_transformador` | 25,465 | Inventario WINTRAFO con coordenadas |
| `dim_breaker` | 11,435 | Dispositivos de maniobra |
| `dim_tipo_breaker` | 6 | Tipos de dispositivo (Cabecera, Reconectador, etc.) |
| `dim_causa` | 58 | Causas de interrupción (CREG × SSPD) |
| `dim_zona` | 118 | Regional × municipio × tipo de población |
| `v_saidi_saifi_regional` | 6 | Indicadores agregados por regional |
| `v_saidi_saifi_transformador` | — | Indicadores por transformador con coordenadas |

---

## Indicadores calculados (2025, sin exclusiones regulatorias)

| Indicador | Valor |
|-----------|------:|
| SAIDI total | 516.2 horas |
| SAIFI total | 43.5 interrupciones/usuario/año |
| Total eventos únicos | 34,942 |
| Total usuarios del sistema | 673,382 |
| Regional con mayor SAIDI | TIBU (131.6 h) |
| Regional con menor SAIDI | AGUACHICA (44.9 h) |

---

## Dependencias principales

| Paquete | Versión mínima | Uso |
|---------|:--------------:|-----|
| `polars` | 1.42.0 | Manipulación de datos columnar |
| `duckdb` | 1.5.4 | Data Warehouse OLAP embebido |
| `fastexcel` | 0.20.2 | Lectura rápida de archivos xlsb/xlsx |
| `matplotlib` | 3.11.0 | Generación de figuras |
| `seaborn` | 0.13.2 | Estilos y temas de gráficas |
| `pyarrow` | 24.0.0 | Soporte formato Parquet |

## Aviso legal

Los datos utilizados en este proyecto son propiedad de **Centrales Eléctricas del Norte de Santander (CENS)** y fueron suministrados exclusivamente con fines académicos en el marco de la Especialización en Analítica de Datos de la Corporación Unificada Nacional de Educación Superior (CUN).

Los archivos de datos originales no están incluidos en este repositorio. Cualquier uso, reproducción o distribución de los datos sin autorización expresa de CENS está prohibido.