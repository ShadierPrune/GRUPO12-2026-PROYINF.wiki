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
