# Mapa del Proyecto — Reconocimiento Acústico de Aves de Bolivia

Guía rápida de ubicación de cada módulo del sistema incluido en esta entrega.

---

## ¿Dónde está cada cosa?

| Tema / Pregunta | Archivo(s) exacto(s) | Qué hace |
| :--- | :--- | :--- |
| **Configuración y rutas globales** | `src/config.py` | Única fuente de rutas (`pathlib`), frecuencias (`22,050 Hz`, `64` bandas Mel, ventanas `4.0 s`) e hiperparámetros. |
| **1. Código de limpieza del dataset** | `src/limpieza/limpiar_dataset.py` | Depura `CSV/manifest_verificado.csv`, verifica audios reales en `Audios/` y genera `dataset_limpio.csv` y `dataset_stats.json`. |
| **2. Extracción de espectrogramas (CNN)** | `src/limpieza/extraer_espectrogramas.py` | Estandariza audios a `22,050 Hz` mono, selecciona ventanas energéticas de `4.0 s`, calcula Mel `64×173` y genera la partición estratificada `splits.csv`. |
| **3. Extracción de 74 rasgos acústicos** | `src/limpieza/extraer_rasgos_acusticos.py` | Calcula `74` descriptores numéricos sin etiquetas (32 sub-bandas Mel, 10 espectrales, 26 MFCC/ΔMFCC, 6 de ritmo/energía) en `unsupervised_features.csv`. |
| **4. Modelo Supervisado (CNN 2D)** | `src/modelos/cnn_supervisado.py`<br>`src/modelos/dataset_pytorch.py` | Arquitectura `BirdCNN2D` (`248,911` parámetros) + Dataset PyTorch con normalización, `SpecAugment` y `WeightedRandomSampler`. |
| **5. Modelo No Supervisado** | `src/modelos/clustering_no_supervisado.py` | Define `PCA`, `t-SNE`, `K-Means`, `Jerárquico Ward`, `HDBSCAN`, métricas internas (`Silhouette`, `Davies-Bouldin`, `Calinski-Harabasz`), métricas post-hoc (`NMI`, `ARI`) y etiquetado bioacústico. |
| **6. Entrenamiento Supervisado** | `src/entrenamiento/entrenar_supervisado.py` | Entrena `BirdCNN2D` con `AdamW`, `ReduceLROnPlateau` y `Early Stopping`, guarda `best_bird_cnn.pt` y `training_history.json`. |
| **7. Evaluación y Matriz de Confusión** | `src/entrenamiento/evaluar_supervisado.py` | Evalúa el checkpoint en el conjunto `test` y genera `test_metrics.json`, `confusion_matrix.json`, `classification_report.json` y `quality_error_analysis.json`. |
| **8. Entrenamiento No Supervisado** | `src/entrenamiento/entrenar_no_supervisado.py` | Ejecuta `PCA`, `t-SNE 2D`, barrido de `K`, compara `K-Means` / `Ward` / `HDBSCAN`, exporta `unsupervised_clustering.joblib`, `unsupervised_overview.json` y `unsupervised_points.json`. |
| **9. Generadores de figuras estadísticas** | `src/graficas/estilos.py`<br>`src/graficas/graficas_dataset.py`<br>`src/graficas/graficas_supervisado.py`<br>`src/graficas/graficas_no_supervisado.py`<br>`src/graficas/graficas_comparativa.py`<br>`src/graficas/generar_todas.py` | Scripts modulares para generar figuras estadísticas a 300 DPI por tema (Dataset, Supervisado, No Supervisado y Comparativa). |
| **10. Gráficas y vistas interactivas (Web)** | `frontend/src/graficas/DatasetExplorer.jsx`<br>`frontend/src/graficas/ModelMetrics.jsx`<br>`frontend/src/graficas/UnsupervisedExplorer.jsx`<br>`frontend/src/graficas/ModelComparison.jsx` | Interfaz web de análisis (una gráfica/tabla a la vez con menú lateral): Dataset, Supervisado (CNN), No Supervisado y Comparativa entre modelos. |
| **11. Detector de audio en vivo (Web)** | `frontend/src/detector/AudioDetector.jsx`<br>`frontend/src/utils/audioRecorder.js` | Subida de `.wav`/`.mp3`, grabación por micrófono o prueba con muestras del dataset y visualización de espectrograma + Top-5. |
| **12. Layout y entrenamiento en vivo (Web)** | `frontend/src/layout/Header.jsx`<br>`frontend/src/layout/AnalysisWorkbench.jsx`<br>`frontend/src/layout/TrainingModal.jsx`<br>`frontend/src/api/client.js` | Cabecera, botón **Entrenar en vivo** (con progreso y recarga automática), menú lateral de vistas únicas y cliente HTTP. |
| **13. Backend API, Inferencia y Runner** | `backend/main.py`<br>`backend/audio_inference.py`<br>`backend/pipeline_runner.py` | Endpoints FastAPI (`/api/health`, `/api/dataset/*`, `/api/predict*`, `/api/metrics/overview`, `/api/unsupervised/*`, `/api/pipeline/*`) e inferencia/entrenamiento en vivo. |
| **14. Modelos preentrenados y métricas** | `artifacts/models/`<br>`artifacts/metrics/` | Checkpoints (`best_bird_cnn.pt`, `unsupervised_clustering.joblib`) y todos los JSON consumidos por la web. |
| **15. Audios y manifiesto base** | `Audios/`<br>`CSV/manifest_verificado.csv`<br>`data/processed/` | Grabaciones originales por especie, manifiesto verificado y tablas procesadas. |

---

## Estructura de la carpeta de entrega

```text
Proyecto_Aves_Bolivia_Entrega/
├── LEEME_GUIA_EJECUCION.txt                   # Guía rápida de instalación y ejecución
├── MAPA_DEL_PROYECTO.md                       # Este índice rápido
├── requirements.txt                           # Dependencias Python
├── Audios/                                    # Audios originales por especie
├── CSV/manifest_verificado.csv                # Manifiesto base del dataset
├── data/processed/                            # CSV limpios, splits y rasgos extraídos
├── artifacts/
│   ├── models/                                # best_bird_cnn.pt y unsupervised_clustering.joblib
│   └── metrics/                               # Métricas JSON precalculadas
├── backend/                                   # API FastAPI e inferencia/entrenamiento en vivo
├── src/
│   ├── config.py                              # Rutas e hiperparámetros globales
│   ├── limpieza/                              # Limpieza CSV, Mel 64x173 y 74 rasgos
│   ├── modelos/                               # BirdCNN2D, Dataset PyTorch y Clustering
│   ├── entrenamiento/                         # Scripts de entrenamiento y evaluación
│   └── graficas/                              # Generación modular de figuras estadísticas
└── frontend/                                  # Aplicación React + Vite lista para npm install
```

---

## Comandos rápidos en Windows PowerShell

### Iniciar la aplicación web (2 terminales)
- **Terminal 1 (Backend FastAPI):**
  ```powershell
  .\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
  ```
- **Terminal 2 (Frontend React):**
  ```powershell
  cd frontend
  npm run dev
  ```
- Abrir: **http://127.0.0.1:5173**
