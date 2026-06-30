## Quality Issue 1

El primer quality issue en el que nos centramos fue en los de seguridad, más específicamente en los cuales faltaba eliminar la versión usada, relacionada con la siguiente línea de código: `const app = express();`

se cambio :dadadad por afwadada

El cambio se realizó en los siguientes archivos:
* api-simulacion/src/server.ts
* auth-api/src/app.js
* ocr-api/index.js
* ocr-service/index.js
* signer/src/app.js
* src/app.js

Y se puede comprobar al inspeccionar elemento y ver que ya no menciona que estamos usando Express

<img width="1867" alt="image" src="https://github.com/user-attachments/assets/37795570-e974-40ab-92c3-7018df8bcfd6" />

## Quality Issue 2

Se tuvo que cambiar "var" por "let" en el archivo: **api-simulacion/src/server.js**, en las líneas:

* 2
* 4
* 13
* 18
* 19
* 21
* 22
* 29
* 30

En el README dentro de inspections se menciona como se realizó la evaluación con sonar y se analiza un poco.

## Resultado:

Entonces ya no muestra que estamos usando Express y el cambio en el archivo **api-simulacion/src/server.js** está más estandarizado. Lo relevante que pasa es que disminuyen lo errores de seguridad, pero los de mantenibilidad y confiabilidad (Reliability) aumentan mucho, además se menciona que no se pasa el Quality Gate, esto se debe a que, conociendo los issues de la primera evaluación y como decidimos no hacerlo, entonces no se puede pasar la prueba. El aumento de los errores se puede deber que ahora hace un escaneo más general y considera más cosas.

Finalmente se muestra a continuación el estado inicial después de la primera evaluación y después de la segunda evaluación.

# ANTES
<img width="1867" alt="EstadoGeneralPreCambios" src="https://github.com/user-attachments/assets/af9b0043-4a42-42dd-b5ff-f79521d40feb" />

# DESPUES
<img width="1868" alt="EstadoGeneralPostCambio" src="https://github.com/user-attachments/assets/1b10434e-74d3-46c9-b336-440c20792b55" />


