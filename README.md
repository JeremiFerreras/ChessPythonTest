# ChessPythonTest — CHESSMIND 1.9.0 test harness

Este repositorio prepara la validación reproducible de CHESSMIND 1.9.0: matriz Windows/Ubuntu, pytest completo, autodiagnóstico con UCI simulado y benchmark manual con Stockfish real.

## Estado de publicación

La rama `test-harness/chessmind-1.9.0` contiene la configuración de CI y la documentación. **El ZIP de código fuente todavía no está dentro del repositorio**: el conector GitHub disponible en esta sesión puede escribir archivos de texto, pero no transferir directamente el ZIP binario desde el entorno local. No se debe interpretar una ejecución sin paquete como una prueba superada.

Para activar la CI, añade al directorio raíz el archivo `CHESSMIND_1.9.0_SOURCE_GITHUB.zip` (el paquete fuente sin pesos de modelo) y haz push. El workflow detectará el archivo y ejecutará las pruebas en Windows y Ubuntu. Si el archivo falta, la CI lo indicará como pendiente y no marcará la suite como aprobada.

## Instalación

Usa el paquete completo `CHESSMIND_1.9.0_TEST_READY.zip` entregado junto a esta actualización para instalar y probar el proyecto localmente. En Windows extrae el ZIP, ejecuta `setup_all.bat` y después `start.bat`. El instalador comprueba los hashes de modelos y del motor descargados. El paquete fuente de CI no contiene los pesos `.pt` ni ejecutables de motores.

## Pruebas y comparativas

Cuando esté agregado el ZIP de código fuente, cada push y pull request ejecutará Python 3.11 en Ubuntu y Windows: compilación, suite pytest completa, arranque de CLI y autoprueba UCI simulada. Los informes JUnit quedarán como artefactos.

El benchmark de motor real es manual (`run_engine_benchmark`) y requiere Stockfish 19. Compara el perfil fijo documentado en 1.8 (3 líneas / 320 ms) con el perfil adaptativo 1.9 (1/2/3 líneas; 200/260/320 ms). Registra tiempo, nodos, profundidad, NPS, CPU, memoria y respuestas legales. Los escenarios de búsqueda son sintéticos; no equivalen a las predicciones reales de Maia ni a una medición de fuerza ajedrecística.

La calidad predictiva de Maia se mide por separado con top-1/top-3 en partidas reales. No se debe comparar el porcentaje de aciertos de Maia con el ahorro de tiempo del benchmark como si fueran la misma métrica.

Consulta `TESTING_STATUS_1.9.0.md` para los resultados y limitaciones actuales.
