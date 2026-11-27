# 🛢️ Extracción de petróleo y gas en Argentina — Análisis y Machine Learning

Este es el trabajo final de **Ciencia de Datos** (UTN Facultad Regional Córdoba, Ingeniería en Sistemas de Información, curso 5K1, Grupo 6, 2026).

Trabajamos con los datos abiertos de producción por pozo publicados por la Secretaría de Energía (Capítulo IV). Primero los auditamos y limpiamos. Después buscamos qué patrones explican el rendimiento de los pozos y armamos un modelo que predice su perfil productivo.

📓 **Notebook:** [`notebooks/analisis_hidrocarburos_argentina.ipynb`](notebooks/analisis_hidrocarburos_argentina.ipynb) · [versión en Kaggle](https://www.kaggle.com/code/oscaralfrm/proyecto-cdd-g6-argentina-gas-y-petroleo)  
📊 **Presentación:** [`reports/presentacion_final.pdf`](reports/presentacion_final.pdf)

---

## Pregunta guía

> ¿Qué patrones (geográficos, del tipo de recurso, operativos e históricos) están asociados con el rendimiento de los pozos de petróleo y gas en Argentina?

## Dataset

| | |
|---|---|
| Fuente | [Producción de petróleo y gas por pozo (Capítulo IV)](https://datos.gob.ar/dataset/energia-produccion-petroleo-gas-por-pozo-capitulo-iv), Secretaría de Energía |
| Período | Enero a agosto de 2026 (agosto se excluyó por estar incompleto) |
| Tamaño crudo | 619.576 registros × 38 columnas (~200 MB) |
| Granularidad | Un registro equivale a un pozo en un mes |
| Dataset activo | 167.086 registros después de la limpieza (−72,9 %) |

El CSV no está incluido en el repositorio por su tamaño. En [`data/README.md`](data/README.md) se explica cómo obtenerlo.

## Pipeline

1. **ETL y calidad de datos.** Filtramos los registros por actividad física (que tengan producción de petróleo, gas o agua), corregimos problemas de codificación (*mojibake*), detectamos y excluimos el mes incompleto, y tratamos los faltantes: `observaciones` tenía 94,63 % de nulos y se descartó, y 22.295 registros sin clasificación se etiquetaron como "No clasificado".
2. **Análisis exploratorio.** Boxplots por provincia, mapas de coropletas (API Georef) y una matriz de correlación de Pearson.
3. **Outliers.** Usamos el método IQR por provincia. En lugar de eliminar los valores extremos, medimos cuánto aportaban: en Neuquén, **el 14,69 % de los registros concentra el 79,52 % de la producción petrolera**.
4. **Clustering con K-Means.** Agrupamos según caudal diario de petróleo, caudal diario de gas y *water cut*, y elegimos **k = 4** con los índices de Calinski-Harabasz y silueta. Así se construyó la variable objetivo `perfil_rendimiento`.
5. **Clasificación con Random Forest.** Predijimos el perfil a partir de variables geológicas y operativas y de rezagos del mes anterior, comparando cuatro configuraciones: sin balanceo, submuestreo, SMOTE y `class_weight`.
6. **Cold Start.** Volvimos a entrenar sin las variables de rezago para evaluar pozos sin historial.
7. **Pozos Estrella.** Nos enfocamos en el segmento de alta producción (más de 213,03 m³/mes, con TEF mayor a 15 días).

![Del dato crudo al dataset activo](images/01_limpieza_dataset.png)

## Resultados principales

**Perfiles productivos (K-Means, k = 4)**

| Perfil | Descripción |
|---|---|
| C0 | Convencional con bajo *water cut* |
| C1 | Alto GOR (predominio de gas) |
| C2 | Convencional maduro, con *water cut* elevado (~68 % de los registros) |
| C3 | No convencional de alta productividad |

![Clusters](images/02_clusters_kmeans.png)

**Clasificación (Random Forest)**

| Escenario | Resultado |
|---|---|
| Con historial (rezago del mes anterior), sin balanceo | **F1 macro ≈ 0,939**, Accuracy ≈ 0,958 |
| Submuestreo | Mejor *recall* de la clase minoritaria C1 (≈ 0,957), a costa del desempeño global |
| **Cold Start** (sin rezagos) | El rendimiento global baja a aproximadamente **68–78 %** |

![Balanceo de clases](images/03_balanceo_random_forest.png)

> 💡 **Hallazgo clave:** el F1 alto dependía en buena medida de la *inercia productiva* del pozo, es decir, de su comportamiento en el mes anterior. Para pozos con historial conviene usar el modelo sin balanceo y con rezagos. Para pozos nuevos hay que aceptar un desempeño menor y evaluar el ajuste de pesos.

![Cold Start](images/04_cold_start.png)

**Pozos Estrella**

- Son 19.281 registros, alrededor del 12 % del dataset activo, y concentran **más del 75 % de la producción de petróleo**.
- Se reparten entre Neuquén (12.326), Chubut (3.411) y Mendoza (1.872).
- La correlación entre profundidad y producción sube de 0,23 en el dataset general a **0,41** dentro de este segmento. Es una asociación, no una relación causal.

![Pozos Estrella](images/05_pozos_estrella.png)

## Limitaciones

- El modelo de Pozos Estrella se entrenó sobre un segmento seleccionado, así que no se puede generalizar a pozos marginales ni nuevos.
- Predecir un perfil productivo no equivale a predecir rentabilidad ni el éxito de una perforación.
- En la matriz de Pearson, las variables categóricas codificadas como números no representan magnitudes físicas.

## Cómo ejecutarlo

```bash
git clone https://github.com/oscaralfrm/argentina-gas-y-petroleo-ml.git
cd argentina-gas-y-petroleo-ml
pip install -r requirements.txt
# colocar el CSV en data/datos_produccion.csv (ver data/README.md)
jupyter notebook notebooks/analisis_hidrocarburos_argentina.ipynb
```

La notebook detecta automáticamente dónde está el dataset: en Kaggle (`/kaggle/input/...`), en local (`data/`) o, como alternativa, lo descarga desde Google Drive. Para los mapas usa `provincias.geojson` si está junto al dataset y, si no, lo descarga de la API Georef (requiere Internet).

## Estructura

```
├── notebooks/   notebook completa con outputs
├── reports/     presentación final (PDF)
├── images/      figuras usadas en este README
├── data/        instrucciones para obtener el dataset
└── requirements.txt
```

## Equipo — Grupo 6

- Jimena Adragna
- Anabella Donet
- Gabriel Lucini
- Agustina Martinet
- Mariana Milhas Mac Dougall
- Oscar Alfonso Romero Moreno
- Mauricio Salum
- Micaela Zeheiri

**Docentes:** Calixto Alejandro Maldonado · Marisa del Carmen Callejas · Sebastián Federico Oliva

---

*Proyecto académico. Datos públicos de la Secretaría de Energía de la República Argentina.*