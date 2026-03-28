| Alpha | Estado | Justificacion |
|-------|--------|-------------|
| Oportunidad | Value Established | Aunque el esquema de la solución existe y la solución es tangible con algunas restricciones, los riesgos aún no son claros por lo que no hay certeza de abordarlos. |
| Stakeholders | Involved | Se tiene comunicación con el cliente a partir de un portal para realizarle preguntas. También se tienen reuniones eventuales |
| Requerimientos | Coherent | Características principales y razón fundamental claras, más nuevos requerimientos han sido solicitados por lo que debe revisarse. |
| Sistemas de Software | Demonstrable | Funcionalidades importantes como simulación, ocr ya fueron demostradas además de sus interfaces, ha falta de implementar. Documentado. |
| Trabajo | Under control | Las tareas están siendo completadas, el progreso es medible y la planificación está aumentando, pero todavía queda mucho por terminar. |
| Equipo | Collaborating | El equipo se conoce, si trabajamos como equipo y con buena comunicación, pero todavía no desarrollamos código trabajando con el nuevo integrante. |
| Forma de trabajar | In use | La forma de trabajo está en uso, ya que se aplican prácticas definidas (como el uso de ramas) y herramientas de desarrollo (como Docker), adaptadas al contexto y necesidades del cliente. Todavía falta que el nuevo integrante se acostumbre a las prácticas. |


- Opportunity: define por qué vale la pena el proyecto. Estados: Identified, Solution Needed, Value Established, Viable, Addressed, Benefit Accrued.
- Stakeholders: personas o grupos involucrados o afectados. Estados: Recognized, Represented, Involved, In Agreement, Satisfied for Deployment, Satisfied in Use.
- Requirements: lo que el sistema debe hacer. Estados: Conceived, Bounded, Coherent, Acceptable, Addressed, Fulfilled.
- Software System: el sistema que se construye. Estados: Architecture Selected, Demonstrable, Usable, Ready, Operational, Retired.
- Team: equipo de desarrollo. Estados: Seeded, Formed, Collaborating, Performing, Adjourned.
- Work: tareas del proyecto. Estados: Initiated, Prepared, Started, Under Control, Concluded, Closed.
- Way of Working: procesos y prácticas usadas. Estados: Principles Established, Foundation Established, In Use, In Place, Working Well, Retired.

| Id | Requisito HU | Estado actual | Evidencia | Comentario |
|----|------------|-------|-------|--------|
| HU01 | Como persona interesada en un crédito, quiero simular diversos escenarios de un crédito, ajustando parámetros como el monto, el número de cuotas y la fecha de la primera cuota, para evaluar las condiciones del préstamo y tomar una decisión informada sobre si solicitarlo a la institución. | Implementado | Módulo api-simulacion + video Hito 3 muestra flujo completo | Terminada. Funcionalidad visible y demostrada. |
| HU02 | Como cliente del banco, Quiero completar un formulario con mis datos y documentación, Para enviar una solicitud de préstamo y recibir el estado correspondiente a la solicitud. | Parcialmente implementado | Formulario en frontend-banco, módulo en src/ | Flujo visible en video pero no concluido formalmente. |
| HU03 | Como solicitante de crédito, quiero solicitar un crédito y recibir un resultado automático basado en un scoring de riesgo, para saber si mi solicitud fue aprobada. | Parcialmente implementado | Módulo scoring-frontend + scoringService.js presentes | Falta implementar en front y definir parámetros |
| HU04 | Como cliente, quiero poder ingresar datos a través de imágenes en los formularios, para no escribir toda la información a mano y perder tiempo | Parcialmente implementado | Módulos ocr-api y ocr-service en el repositorio | Infraestructura OCR presente para cédulas de identidad pero falta integrarlo en el formulario. |
| HU05 | Como cliente con un crédito aprobado, quiero poder firmar de forma digital, para poder aceptar el crédito, evitando tener que ir a alguna sucursal de forma presencial. | Parcialmente implementado | Firma en proceso; sección ya creada en el frontend, implementación pendiente. | Falta implementar con que se va a realizar la firma digital |
| HU06 | Como posible cliente, quiero poder guardar mis simulaciones, para así, si llegase a preferir una simulación anterior, pueda volver a cargarla y continuar el proceso de solicitud del prestamos. | Parcialmente implementado | Video Hito 5 muestra historial de simulaciones: | Ya se pueden guardar simulaciones |

## Alphas prioritarios

### Requerimientos

- Este alpha está en el nivel de SOLUCIÓN, y cómo este proyecto comenzó para encontrar una solución para mejorar la experiencia del cliente digitalizando el proceso del préstamo, este alpha es imprescindible, puesto que entender los requerimientos del cliente es clave para poder trabajar y estar en sintonía, desarrollando un producto que se ajuste a las necesidades de él, y que realmente resuelva el problema de manera efectiva.
- Medidas: trabajar la solución para que cumpla con los requerimientos, mantener los cambios bajo control al establecer límites claros y añadir las nuevas características solicitadas.


### Sistema de Software

- Este Alpha es la parte principal del proyecto, pues nosotros nos centramos principalmente en que el software funcione como se espera, cumpla con los requerimientos y pruebas de rendimiento, esté debidamente documentado y disponible.
- Medidas: Implementar funcionalidades que actualmente están en proceso, medir el rendimiento de estas y lanzar el sistema.

### Equipo

- Esencial para el desarrollo final del proyecto, dado que es imprescindible una respuesta rápida a errores, cumplir las metas y compromisos, además de que por el progreso actual es importante minimizar trabajo innecesario y volver a partes que deberían estar realizadas. Así conseguiremos un balance que beneficia el trabajo.
- Medidas: Tratar de entregar código limpio (funcionalidades necesarias), asegurar correctitud con pruebas para evitar retrabajo, co-evaluar progreso para asegurar cumplimiento de objetivos.
