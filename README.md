# ChessPythonTest — CHESSMIND laboratory

Laboratorio de regresión, reproducción de partidas y estrés para CHESSMIND. Cada push a esta rama o PR contra `main` ejecuta las pruebas de regresión y, si el código pasa a la etapa de ejecución, abre un laboratorio con Stockfish real.

## Paquetes necesarios en la raíz de la rama

- `CHESSMIND_1.9.0_SOURCE_GITHUB.zip`: base subida por el propietario.
- `CHESSMIND_1.9.1_LAB_PATCH.zip`: overlay que añade la versión 1.9.1, instrumentación y herramientas de laboratorio.

El workflow aplica primero la base y luego el patch, para reproducir la instalación exacta de 1.9.1.

## Qué hace cada Action

1. Ejecuta compileall, pytest completo, CLI y autoprueba UCI en Ubuntu y Windows.
2. En Windows descarga Stockfish 19 desde su lanzamiento oficial y verifica SHA-256 y el handshake UCI.
3. Simula partidas emparejadas sin Pre-Moves y con Pre-Moves adaptativos.
4. Mide latencias p50/p95/máxima, aciertos y fallos de Pre-Moves, nodos/NPS, CPU, RSS, número de procesos/hilos y handles/FDs.
5. Fuerza contención entre llamadas, una ráfaga de motores en paralelo, cancelaciones repetidas y fallos UCI intencionados.
6. Comprueba que no queden procesos hijos ni lectores UCI vivos y publica los informes JSON como artefactos.

El laboratorio es headless: ejercita Stockfish, UCI, la orquestación y los módulos de juego; no captura una sesión de escritorio ni calibra visión en una pantalla real. El paquete fuente no contiene los pesos Maia: el laboratorio utiliza la ruta de fallback MultiPV y no presenta eso como precisión real de Maia.

## Resultados

Abre la pestaña **Actions**, selecciona la ejecución más reciente y descarga `chessmind-1.9.1-lab-<run-id>`. El JSON incluye las mediciones y los casos fallidos. Las pruebas de laboratorio deben interpretarse con la configuración y hardware de la ejecución; no se publican porcentajes de aceleración hasta que los datos emparejados los soporten.

## Descargas

El overlay 1.9.1 se publica junto al artefacto de instalación completa. No mezcles el ZIP TEST READY con el source overlay: el primero es para instalar localmente, el segundo es el que Actions aplica sobre el source base.
