# Proyecto 4 — Predicción mensual del hurto de motocicletas por municipio

Introducción a la Ciencia de los Datos · Universidad del Valle · 2026-II
Grupo: Diego Andrés Bolaños Isiquita, Diego Alejandro Gómez Puentes, David Stiven Mujanajinsoy Jajoy.

Código del artículo: Pipeline de scikit-learn, validación cruzada K-Fold estratificada (K = 5), Grid Search, prueba temporal y análisis de sesgo y equidad.

## Contenido

| Archivo | Descripción |
|---|---|
| `notebook_final.ipynb` | Notebook ejecutable que genera todas las tablas y figuras del artículo |
| `datos_limpios.parquet` | Tabla municipio-mes (182.350 filas) generada en la Fase B del Proyecto 2/3 a partir del CSV de la Policía Nacional |
| `serie_mensual_nacional.csv` | Totales nacionales por mes y tipo de vehículo (2010–2026, 656.635 hurtos), exportados de la bodega del Proyecto 1; se usan solo en la Figura 1 |
| `requirements.txt` | Dependencias |

## Cómo reproducir

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebook_final.ipynb      # luego: Kernel > Restart & Run All
```

`datos_limpios.parquet` y `serie_mensual_nacional.csv` deben estar en la misma carpeta que el notebook. La ejecución completa toma unos 10 minutos en un equipo de 2 núcleos; la mayor parte del tiempo se va en el Grid Search de HistGradientBoosting y en la validación cruzada de Random Forest.

## Salidas

- `figuras/` — Figuras 1 a 6 del artículo (PNG, legibles en blanco y negro).
- `tablas/` — Resultados de las grillas, la tabla comparativa de modelos (Tabla 2), los errores por rango (Tabla 3) y el análisis de sesgo (Tabla 4) en CSV.

## Decisiones de reproducibilidad

- `random_state = 42` en pliegues, modelos y búsquedas.
- Todo el preprocesamiento (`StandardScaler` sobre las variables numéricas) va dentro de un `Pipeline`, de modo que se ajusta solo con la parte de entrenamiento de cada pliegue.
- Desarrollo: enero de 2012 a diciembre de 2024. Prueba final: enero de 2025 a julio de 2026 (se evalúa una sola vez).
- Fuente de datos: Policía Nacional de Colombia, *Reporte Hurto por Modalidades Policía Nacional*, datos.gov.co (conjunto `9vha-vh9n`).
