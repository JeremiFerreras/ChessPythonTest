# CHESSMIND 1.9.1 — resultados locales y alcance del laboratorio

## Checks locales (fake UCI, no Stockfish real)

- Compilación Python: PASS.
- `tests/test_uci_lifecycle.py` + `tests/test_lab_harness.py`: 9 passed.
- `tools/run_lab.py --help`: PASS.
- `tools/benchmark_premoves.py --help`: PASS.
- Suite de fallos forzados: 5/5 PASS.
  - Fallo durante handshake UCI: proceso hijo recogido.
  - Caída durante búsqueda: error UCI notificado y proceso recogido.
  - Búsqueda artificial de 5 segundos cancelada y motor reutilizado: 20.61 ms medidos en esta ejecución simulada.
  - Flood de 18,000 líneas info: cola limitada a 4,096, se descartaron 13,763 líneas de telemetría, se conservó bestmove y no quedó lector/proceso vivo.
  - Seis ciclos abrir/cerrar: cero hilos lectores y cero PIDs hijos vivos.

Estas pruebas usan un motor UCI falso determinista. La cifra de 20.61 ms no es Stockfish ni un benchmark de velocidad del motor real.

## CI base 1.9.0

La suite completa de la base source 1.9.0 pasó en Ubuntu y Windows (Python 3.11): instalación de dependencias, compilación, pytest, CLI y autoprueba UCI.

## CI 1.9.1 y laboratorio Stockfish real

Pendiente de incorporar el overlay `CHESSMIND_1.9.1_LAB_PATCH.zip` a la rama. Cuando esté presente, cada Action aplicará el overlay, repetirá pytest en Ubuntu/Windows y abrirá un stress-lab Windows con Stockfish 19.

## Alcance / limitaciones

- Los pesos de Maia no están incluidos en el source ZIP. El lab headless usa fallback MultiPV; no mide precisión de Maia.
- No realiza captura de pantalla ni prueba una sesión GUI real. Se deben hacer más adelante pruebas de cámara/visión en el PC Windows real.
- El benchmark compara latencia de la ruta de respuesta; la trayectoria de dos partidas puede divergir después de la apertura compartida. No es una comparación Elo.
- CPU, RSS, threads, handles/FDs y PID huérfanos se registran en la línea temporal. El crecimiento RSS es una señal, no por sí solo prueba concluyente de leak.
- No afirmar aceleración antes de revisar el artefacto Stockfish real.
