# Iteración HU 1:

## Rationale:

En base al análisis de la arquitectura de software actual y al Concern 1, se llegó a la conclusión de que para permitir la implementación de un modelo predictivo que generase una simulación personalizada para un cliente específico a partir de sus datos (historial de deudas, estabilidad laboral, sueldo actual, entre otros), era necesario refactorizar el microservicio de simulación desde una arquitectura monolítica a una basada en capas. Esto permite cumplir con distintos estándares de calidad ISO 25010 definidos en el Concern, como lo son mejorar la mantenibilidad del código, en caso de realizar modificaciones futuras a alguno de los modelos (antes era un código espagueti); facilitar el testeo, haciendo que la capa de servicios (`simulacion-service.ts`) pueda ser instanciada y probada de forma aislada; y lo más importante, permitir la coexistencia entre el modelo determinista, que se encarga de calcular el valor de las cuotas, y el predictivo, que calcula la oferta personalizada según los datos del cliente.

## Registro de cambios:

* Parte afectada: `simulacion/src` (microservicio de simulación)
* Estado anterior:
  - El código originalmente estaba organizado como un monolito de un solo archivo, por lo que la definición de rutas, la lógica del cálculo de costo de cuotas, y la persistencia de datos estaba en un único archivo.
<p align="center">
  <img width="268" height="198" alt="ingesoft" src="https://github.com/user-attachments/assets/d9f71f34-5eab-4e46-a9c3-03f09d6957e6" />
</p>

* Estado actual:
  - Se dividió el archivo `server.ts` y se reestructuró el microservicio implementando una arquitectura de capas.
  - Se crearon las siguientes carpetas en el código:
    - `src/routes/`: Contiene `simulacion.routes.ts`. Define exclusivamente los endpoints de la API.
    - `src/controllers/`: Contiene `simulacion.controller.ts`. Responsable de interceptar la petición HTTP, validar los tipos de datos de entrada y retornar los códigos de estado HTTP (200, 400, 500).
    - `src/services/`: Contiene `simulacion.service.ts`. Contiene la lógica de cálculo de cuotas financieras.
    - `src/repositories/`: Contiene `simulacion.repository.ts`. Centraliza todas las consultas SQL.

  - El archivo `server.ts` se redujo exclusivamente a la configuración e inicialización de Express.
<p align="center">
  <img width="286" height="373" alt="image" src="https://github.com/user-attachments/assets/2ae7e22a-25cd-4acb-939c-8c1c26c25d7b" />
</p>

# Iteración HU 11:

## Rationale:

Durante la evaluación arquitectónica se identificó como concern relevante la seguridad y protección de datos financieros y personales. Dado que esta funcionalidad procesa documentación sensible como cédulas de identidad, liquidaciones de sueldo y otros antecedentes financieros, se consideró necesario complementar la historia con requisitos explícitos de protección y control de acceso. Este cambio no modifica el comportamiento funcional principal de la historia, sino que fortalece sus criterios de aceptación para alinearlos con los atributos de calidad identificados durante el análisis arquitectónico.

## Registro de cambios:
- Se incorpora un nuevo criterio de aceptación relacionado con la protección de la información procesada durante la validación documental.
- CA: Los documentos cargados por el cliente sólo podrán ser procesados y consultados por usuarios autenticados y autorizados.


# Iteración HU02:

## Rationale:

En el HITO 3, se realizó la prueba unitaria número 4, la cuál revisaba cuando se envía la solicitud sin enviar la fotografía del carnet, el resultado fue que detectaba el error y no enviaba la solicitud (lo cual es lo esperado). La importancia de está HU radica en que se pueda solicitar un préstamo correctamente, y fue una de las pruebas unitarias que se decidió realizar puesto que, era vital que en caso de error no empiece a usar información vacía, pues podría tirar algún error más adelante del proceso. 

## Registro de cambios:

Ahora bien, ya que funcionaba correctamente simplemente se decidió añadir un nuevo criterio de aceptación para: 

- **Dado**: el cliente al enviar el formulario **Cuando** lo envía sin adjuntar su carnet **Entonces**: el sistema no le deja enviarlo (tira error). 

# Iteración HU06:

## Rationale:

En el HITO 3 se realizó la prueba unitaria N.° 2.5, la cual consistía en verificar que una simulación configurada con el parámetro `guardar: false` no fuera almacenada. Sin embargo, el resultado fue fallido, ya que el sistema generó un ID y persistió la simulación en la base de datos de todas formas.


## Registro de cambios:

Para solucionar este problema, se realizaron modificaciones en el código de **api-simulación**, específicamente en el servidor y en el controlador, con el fin de que utilizaran correctamente el parámetro `guardar`. Además, se actualizó el archivo de inicialización de la base de datos para que la tabla de simulaciones se creara correctamente.

<p align="center">
<img width="750" height="290" alt="image" src="https://github.com/user-attachments/assets/52c9c0cd-56ec-4d72-bc5e-167c75d7dabc" />
</p>



