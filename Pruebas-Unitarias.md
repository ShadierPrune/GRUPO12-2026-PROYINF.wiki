Las pruebas unitarias se realizan en torno a 4 HU, y su parte "unitaria" da a entender que se desea poder probar una parte en específico del proyecto, además se evalúan con valores "frontera", es decir, si es algún número, se prueba con números o muy chicos o muy grandes para estudiar su funcionamiento.

#### Prueba Unitaria 1 --> HU01: Simulación de préstamo

- Endpoint usado: http://localhost:4000/api/v1/simulacion

<table>
  <tr>
    <th align="center">Descripción</th>
    <th align="center">Resultado Esperado</th>
    <th align="center">Resultado Obtenido</th>
    <th align="center">Estado</th>
  </tr>

  <tr>
    <td align="center">Este caso de prueba intenta probar el caso en que se ingrese 0 al monto del crédito, donde debería tirar obviamente que o no se puede (lógica del negocio), o que la respuesta sea 0 (lógica del cálculo)</td>
    <td align="center">Se espera que el monto total a pagar sea 0, siendo 0 el monto mensual también y que los intereses por pagar sea 0</td>
    <td align="center">Todas las variables que debían ser 0 daban 0 correctamente</td>
    <td align="center">Exitoso</td>
  </tr>

  
</table>

AHORA SI QUE SI

inputs, salida esperada, contexto de ejecución
<table>
  <tr>
    <th align="center">Inputs</th>
    <th align="center">Salida esperada</th>
    <th align="center">Contexto de ejecución</th>
  </tr>

  <tr>
    <td align="center">"monto": 0, "plazo": 6, "taza": 1.5</td>
    <td align="center">Debería dar 0, pues solo era para revisar que no diera montos negativos. Se espera que el monto total a pagar sea 0, siendo 0 el monto mensual también y que los intereses por pagar sea 0, es decir: cuota_esperada == 0, intereses_esperado == 0 y total_pagado == 0</td>
    <td align="center">Este caso de prueba intenta probar el caso en que se ingrese 0 al monto del crédito, donde debería tirar obviamente que o no se puede (lógica del negocio), o que la respuesta sea 0 (lógica del cálculo). Todas las variables que debían ser 0 daban 0 correctamente</td>

  </tr>

  
</table>

#### Prueba Unitaria 2 --> HU06: Guardar simulación

- Endpoint usado: http://localhost:4000/api/v1/simulacion

| Descripción | Resultado esperado | Resultado obtenido | Estado |
|-|-|-|-|
| Guardar una simulación con `guardar: True` | Se generan los cálculos y retorno de `id_simulacion` | Se generó la id y persistió en la DB | Exitoso |

#### Prueba Unitaria 2.5 --> HU06: Guardar simulación (Se revisa el caso contrario a la prueba 2, se añade por redundancia, ambas son útiles para ver lo mismo)

- Endpoint usado: http://localhost:4000/api/v1/simulacion

| Descripción | Resultado esperado | Resultado obtenido | Estado |
|-|-|-|-|
| Guardar una simulación con `guardar: False` | Se generan los cálculos, pero no retorna la `id_simulacion` ni persiste en la DB | Se generó la id y persistió en la DB de igual forma | Fallido |

#### Prueba Unitaria 3 --> HU04: Ingreso de datos a través de imágenes

- Endpoint usado: http://localhost:4500/process

| Descripción | Resultado esperado | Resultado obtenido | Estado |
|----------|------|-------|--------|
| Cliente que sube exitosamente la foto de su carnet de identidad | Respondiendo con éxito 200 (OK) | Se subió exitosamente respondiendo con un estado 200 | Exitoso |

#### Prueba Unitaria 4 --> HU02: Solicitud del préstamo

- Endpoint usado: http://localhost:4500/process

| Descripción | Resultado esperado | Resultado obtenido | Estado |
|----------|------|-------|--------|
| Simula a un cliente que, por accidente, apretó "Enviar" sin adjuntar la foto del carnet | El backend sea capaz de atajar el problema a tiempo, rechazando la solicitud ordenadamente con un código 400 (Bad Request) | Respondió exitósamente respondiendo con un código 400 (Bad Request) | Exitoso |