# CHESSMIND 1.9.0 — estado de validación

## Validación local

- `python -m compileall -q chessmind tests tools`: PASS.
- Subconjunto disponible de pytest (adaptative premoves, benchmark configuration y 3 pruebas del HUD): **12 passed**.
- `python main.py --help`: PASS.
- `python tools/benchmark_premoves.py --help`: PASS.

## Pendiente / no certificado

- Suite completa: no se pudo completar en el entorno local porque falta `python-chess`; el entorno no pudo resolver PyPI por DNS. Las pruebas de reglas legales deben correr en CI después de instalar `requirements-test.txt`.
- `python main.py --self-test`: los checks del HUD obsoletos fueron corregidos; los checks de posiciones legales siguen bloqueados por la misma ausencia de `python-chess`.
- Stockfish real en Windows: no ejecutado localmente; el benchmark manual de GitHub Actions está preparado, no medido aún.
- Rendimiento y consumo de CPU/memoria con cámara y modelos reales: pendiente de medición en equipo Windows.

## Hallazgos corregidos

- Tres aserciones del autodiagnóstico todavía esperaban el título de consola de 1.7; se actualizaron a 1.9.
- El test de configuración de pre-moves verifica que el número de líneas cambie con la cobertura objetivo y no supere el límite adaptativo.
- Se separa cobertura de candidatas predichas de cobertura con respuesta Stockfish realmente preparada.

## Interpretación

Los 12 tests aprobados son un subconjunto explícito, no la suite completa. Los benchmarks de coste usan posiciones y distribuciones sintéticas para aislar el trabajo de búsqueda; no son predicciones reales de Maia ni una medida de fuerza de juego. El acierto Top-1/Top-3 debe medirse durante partidas reales y analizarse separadamente del tiempo de búsqueda.
