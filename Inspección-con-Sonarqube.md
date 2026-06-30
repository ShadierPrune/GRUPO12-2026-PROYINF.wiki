<img width="2000" height="400" alt="image" src="https://github.com/user-attachments/assets/6b9052a2-f16d-4f84-a172-77e66ab3ecb2" />

Captura del resultado al realizar la evaluación, la evaluación seleccionada en este caso fue la "JS/TS & WEB", pues fue JavaScript y TypeScript con lo que se trabajó principalmente. Luego de ejecutar la revisión o inspección se muestran los resultados.

## Quality Issue 1

Nosotros primero decidimos centrarnos en los errores de seguridad de los que tenemos 10, la mayoría de ellas son problema de la siguiente línea de código:

`const app = express();`

Ejemplo de alguna de las issues que mencionan esto:

<img width="942" height="688" alt="image" src="https://github.com/user-attachments/assets/23209ea1-4ee7-4937-8eae-fd5ac6f970c2" />

En SonarQube dice lo siguiente en relación a lo anterior (esto ocurre para 6 de los 10 issues de seguridad): *"This framework implicitly discloses version information by default. Make sure it is safe here."* Y luego de investigarlo es que parece que al usar express, esto se añade a algún header, con su version y demás cosas, por lo que, alguna persona con malas intenciones podría recuperar aquel header que revela la versión y buscar vulnerabilidades específicas. Por lo tanto, se debería buscar solucionar esto para todas las instancias en las que se muestran.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2b823851-ce44-474b-9944-9fcbdcdf1715" />

Entonces se debería eliminar donde dice: **X-Powered-By** **Express**

esto ocurre en:
* api-simulacion/src/server.ts
* auth-api/src/app.js
* ocr-api/index.js
* ocr-service/index.js
* signer/src/app.js
* src/app.js

Y una forma de solucionarlo sería colocando está línea de código despues del `const app = express();`:

`app.disable("x-powered-by");`

y eso debería no mostrar lo usado en los headers. La implementación de esto se trabajará en [Mejoramiento de HUs](Mejoramiento-de-HUs)


## Quality Issue 2

En mantenibilidad vemos 10 issues con un alto impacto, dentro de las cuales 9 corresponden al mismo error o problema: **Unexpected var, use let or const instead**, y aquí se muestra un ejemplo de una issue de ese tipo:

<img width="1436" alt="image" src="https://github.com/user-attachments/assets/57cdac8b-9160-44ac-8a64-ac9f1ac34d45" />





