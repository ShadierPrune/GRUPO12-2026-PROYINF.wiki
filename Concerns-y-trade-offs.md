
# 1. Implementación de modalidad predictiva en sistema de simulación. 

Se quiere implementar una modalidad predictiva al sistema de simulación, de tal forma que a partir de datos del cliente (como remuneración, historial financiero, antigüedad del trabajo) el sistema recomiende las mejores condiciones del préstamo a tomar. Esto significa que el sistema debe soportar la modalidad inicial (determinista) y la modalidad nueva (predictiva).

## Atributos de calidad afectados por el concern (según ISO 25010):

- Usabilidad: Respecto a operabilidad (“Operability”), el sistema debería dejar al usuario cambiar de modelo fácilmente, asegurando que las simulaciones anteriores ni los datos de la simulación en proceso se pierdan.
- Adecuación Funcional: Respecto a pertinencia funcional (“Functional appropriateness”), el sistema debe permitir que se pueda utilizar tanto el modelo predictivo (idealmente una recomendación de préstamo inicial) como el modelo determinista (para quienes prefieren asignar manualmente los parámetros del préstamo.
- Eficiencia de rendimiento: Respecto a comportamiento temporal (“Time behavior”), cuando un cliente quiera cambiar de un modelo de simulación a otro, el cambio debería hacerse en el menor tiempo posible.
- Compatibilidad: Respecto a coexistencia ("Co-existency"), ambas modalidades deben funcionar dentro de la misma infraestructura sin abusar de los recursos. Si el modelo predictivo consume muchos recursos, de todas formas no se debería ralentizar al determinista con el cálculo de las cuotas.

## Decisiones de arquitectura requeridas:

Una arquitectura de tipo Event-Driven podría funcionar en este contexto ya que, por ejemplo, si un cliente ingresa sus datos de antecedentes históricos entonces se enviaría o activaría un evento al que el modelo predictivo esté suscrito, y este calcule una oferta personalizada para el cliente, sin afectar al modelo determinista. También puede usarse cuando el cliente modifique los parámetros de la simulación (monto, cantidad de cuotas) y la guarde, activando o enviando otro evento en el que el modelo determinista calcule el valor de las cuotas y el modelo predictivo evalúe la probabilidad de aprobación.

Una arquitectura basada en servicios también funcionaría, pues se tendría que definir un "servicio de simulaciones" y dentro de este tener 2 componentes (el modelo predictivo y el determinista) que compartan la base de datos del banco.

Actualmente nuestro diseño a nivel general implementa una arquitectura de microservicios, donde cada servicio (simulación, OCR, autenticación, base de datos) cumple su función específica. Sin embargo, la parte de simulación sigue una arquitectura casi monolítica en donde todo el código está en un único archivo. Esto hace que añadir la nueva modalidad pedida en el concern sea difícil de implementar y afectaría a la mantenibilidad y la adecuación funcional.

## Trade-offs:

Una solución a este problema es cambiar la arquitectura interna de API Simulación desde una casi monolítica a una basada en capas, separando las responsabilidades y permitiendo la mantenibilidad a largo plazo. En otras palabras, si separamos las capas (tal que Routes → Controllers → Services → Database) se pueden programar ambos modelos en archivos distintos, y si el cliente quisiera cambiar una regla de riesgo en algún momento no se correría el riesgo de pasar a llevar al modelo determinista.

El lado negativo es que habrá una mayor cantidad de código intermedio, o sea que si se quisiera hacer una consulta rápida a la base de datos ahora el dato tendría que viajar a través de múltiples capas, afectando en el rendimiento de la simulación.

# 2. Escaneo de documentos mediante OCR y relleno de datos faltantes. 

El sistema debe extraer información desde documentos digitales validando integridad y consistencia, permitiendo completar manualmente los datos faltantes cuando la captura sea incompleta.

## Atributos de calidad afectados por el concern (según ISO 25010):

- Reliability (Fault-tolerance): El sistema debe ser capaz de manejar escenarios donde el documento sea ilegible o la extracción falle parcialmente, sin que esto provoque la caída o bloqueo del servicio.

- Functional suitability (Func correctness): Es fundamental validar la consistencia de los datos extraídos para asegurar que la información capturada por el OCR sea correcta y precisa antes de almacenarla.

- Usability (Operability): Se debe proveer un mecanismo fluido para que el usuario tome el control y complete manualmente la información que el motor de extracción no pudo reconocer.

## Decisiones de arquitectura requeridas:
Actualmente se usa una arquitectura de microservicios, donde cada servicio es independiente, lo que nos permite modificar el funcionamiento de esta sin afectar en mayoría a los demás servicios. Pero una arquitectura Pipes and Filters para el caso del formulario podría funcionar de forma óptima en este contexto, ya que si un cliente sube un documento digital, la imagen pasaría por filtros independientes (estandarización, OCR y validación). Si el último filtro detecta una captura incompleta, en lugar de lanzar un error, devolvería un objeto con los datos faltantes para que el usuario los complete manualmente sin afectar el flujo de la aplicación.


## Trade-offs:

Para satisfacer el requisito de completar manualmente los datos, se descarta una validación simple de “éxito/fracaso”. Se debería modificar el JSON que devuelve cada vez que se llame a un endpoint del OCR. Como se dijo antes, en lugar de tener solo éxito o fracaso, se podría incorporar un estado intermedio, el cual sería “incompleto”, donde se devolverían los datos que efectivamente se escanearon y, en vacío, los campos faltantes por rellenar además de cambiar la arquitectura del ocr de ser simplemente la api la cual se llama y responde a la Pipes and Filters la cual seguiría una cierta guía para cada documento que le tocara escanear. El problema de esto es que requiere invertir más tiempo de ingeniería, diseñando controladores que manejen estados parciales y una interfaz de usuario dinámica en el formulario, lo que aumenta el costo y el tiempo de desarrollo, aunque se prioriza la usabilidad final.

# 3. Seguridad y protección de datos financieros y personales.


Se maneja información altamente sensible de sus clientes, incluyendo antecedentes personales, documentos de identidad, liquidaciones de sueldo y datos financieros utilizados durante el proceso de simulación, solicitud y evaluación de préstamos. Es necesario garantizar la confidencialidad, integridad y acceso controlado a esta información.

## Atributos de calidad afectados por el concern (según ISO 25010):

- Security: La arquitectura debe asegurar que la información financiera y personal sea accesible únicamente por usuarios y servicios autorizados, además de protegerla frente a modificaciones no autorizadas y garantizar la autenticidad de las operaciones realizadas.

- Reliability: La pérdida, corrupción o modificación indebida de datos podría afectar directamente el proceso de evaluación crediticia. Por ello, la solución debe garantizar la consistencia e integridad de la información durante todo el flujo del préstamo.

- Performance efficiency: La incorporación de mecanismos de seguridad como autenticación, autorización y cifrado agrega procesamiento adicional a las operaciones del sistema. La arquitectura debe equilibrar estos controles con tiempos de respuesta adecuados para no afectar la experiencia del usuario.

- Usability: Las medidas de seguridad deben proteger la información sin generar una complejidad excesiva para los clientes. Procesos de autenticación o validación demasiado invasivos podrían dificultar la solicitud digital de préstamos y aumentar la tasa de abandono.


## Decisiones de arquitectura requeridas:
La arquitectura actual basada en microservicios permite abordar adecuadamente este concern mediante la separación de responsabilidades y el aislamiento de funcionalidades críticas. La existencia de servicios independientes como Auth API, OCR API, API Simulación y Signer permite aplicar controles específicos según la sensibilidad de la información que procesa cada componente. Además, el uso de un API Gateway proporciona un punto centralizado para controlar el acceso a los distintos servicios. Considerando los requisitos derivados de este concern se requiere fortalecer ciertos mecanismos de seguridad mediante:
- Centralización de la autenticación y autorización a través de Auth API.
- Validación de tokens y permisos desde el API Gateway.
- Cifrado de las comunicaciones entre clientes y servicios.
- Implementación de trazabilidad para operaciones críticas.
- Restricción de acceso a documentos procesados por OCR y documentos firmados digitalmente.
- Protección de las integraciones con servicios externos como biometría, firma digital y proveedores de información financiera.

Estas medidas permiten satisfacer los requisitos de seguridad manteniendo la arquitectura actual basada en microservicios.

## Trade-offs:

La incorporación de controles adicionales de autenticación, autorización, auditoría y cifrado incrementa el procesamiento requerido por cada solicitud. Esto mejora la protección de los datos, pero puede aumentar los tiempos de respuesta de algunas operaciones.
La separación en múltiples microservicios permite aislar responsabilidades y aplicar controles específicos, pero también incrementa la cantidad de comunicaciones entre componentes que deben ser protegidas y monitoreadas.
Mecanismos adicionales de validación de identidad y control de acceso fortalecen la seguridad del sistema, aunque pueden introducir pasos adicionales para el usuario y afectar la fluidez del proceso de solicitud.


