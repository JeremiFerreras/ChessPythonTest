# ChessPythonTest — CHESSMIND validation harness

Este repositorio contiene el paquete fuente reproducible de **CHESSMIND 1.9.0**, más una canalización de pruebas para detectar regresiones antes de instalar cambios en el proyecto.

## Descargar e instalar

Descarga `CHESSMIND_1.9.0_SOURCE.zip` desde este repositorio y extrae su contenido en una carpeta nueva. En Windows ejecuta `setup_all.bat` para instalar dependencias, obtener Stockfish y descargar los modelos comprobando sus SHA-256. Después inicia con `start.bat`.

El ZIP de GitHub contiene el código, pruebas, documentación, herramientas y scripts, pero no incluye los pesos `.pt` ni ejecutables de motores. Se descargan durante la instalación desde los orígenes fijados por el proyecto y se verifican con hash. El ZIP de distribución completo que incluye Maia se conserva aparte.

## Qué comprueba la CI

Cada push y pull request ejecuta la suite en Ubuntu y Windows con Python 3.11: compilación, pytest completo, arranque de CLI y autoprueba con motor UCI simulado. Los informes JUnit quedan como artefactos.

La opción manual `run_engine_benchmark` descarga y verifica Stockfish 19 en Windows y compara el perfil fijo documentado en 1.8 (3 líneas / 320 ms) con el perfil adaptativo 1.9 (1/2/3 líneas; 200/260/320 ms). El artefacto registra tiempo, nodos, profundidad, NPS, CPU, memoria y respuestas legales.

Las distribuciones del benchmark son escenarios sintéticos para comparar el coste de búsqueda; no se presentan como predicciones reales de Maia ni como una medida de fuerza ajedrecística. La calidad de Maia se evalúa por separado con precisión top-1/top-3 acumulada durante partidas reales.

## Comparar versiones

El paquete contiene `tools/compare_versions.py` y el informe de hashes 1.8.0 → 1.9.0 en `reports/VERSION_COMPARISON_1.8_TO_1.9.json`. La documentación de las pruebas está en `docs/TESTING_AND_BENCHMARKS.md`.
