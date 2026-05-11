Las pruebas unitarias se realizan en torno a 4 HU, y su parte "unitaria" da a entender que se desea poder probar una parte en específico del proyecto, además se evalúan con valores "frontera", es decir, si es algún número, se prueba con números o muy chicos o muy grandes para estudiar su funcionamiento.

#### Prueba Unitaria 1 --> HU01: Simulación de préstamo

- Endpoint usado: http://localhost:4000/api/v1/simulacion

#### Prueba Unitaria 2 --> HU06: Guardar simulación

- Endpoint usado: http://localhost:4000/api/v1/simulacion

#### Prueba Unitaria 2.5 --> HU06: Guardar simulación (Se revisa el caso contrario a la prueba 2, se añade por redundancia, ambas son útiles para ver lo mismo)

- Endpoint usado: http://localhost:4000/api/v1/simulacion

#### Prueba Unitaria 3 --> HU04: Ingreso de datos a través de imágenes

- Endpoint usado: http://localhost:4500/process

#### Prueba Unitaria 4 --> HU02: Solicitud del préstamo

- Endpoint usado: http://localhost:4500/process