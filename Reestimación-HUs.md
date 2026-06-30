# Definición de escala de Story Points

En el hito 2, para realizar la estimación se definió la siguiente escala de estimación con estos puntos de inflexión:

- 1: Toma poco tiempo o no es necesaria para el flujo principal.
- 3: Medianamente necesaria, más trabajo y tiempo a emplear en el desarrollo.
- 5: Esencial para el funcionamiento del proyecto o los requisitos solicitados.

Considerándose los puntos 2 y 4 como intermedios.

# Justificación de la escala de estimación de Story Points

Se decide mantener la escala de estimación original de 1 a 5 para los siguientes procesos del proyecto. Esta decisión se fundamenta en permitir una comparación directa y consistente entre el esfuerzo estimado que se realizaría en las HU's durante el hito 2 y el esfuerzo real registrado posteriormente. Creemos que cambiar a otra escala afectaría a la comparación durante la nueva estimación. Por otro lado, la experiencia que obtuvimos al trabajar en las Historias de Usuario implementadas (HU9 y HU10) demostraron que la estimación de esfuerzo con la escala actual era precisa y que se ajustó bien a la realidad del desarrollo, por lo que no existe una necesidad real de cambiarla.

# Análisis de precisión de la estimación de Story Points

A continuación, se detalla la situación de las HU implementadas:

## HU09: Simulación personalizada

Esta Historia de Usuario se estimó con la puntuación máxima de Story Points, y se desarrolló por 2 días enfocándose exclusivamente en la maquetación inicial del frontend. Creemos que como solo la creación de la interfaz y la simulación visual requirieran 2 días enteros de trabajo se confirma la alta complejidad de la HU. Además, considerando que todavía faltan implementar el resto de las tareas, como la lógica de cálculo, conexión de endpoints, el manejo de archivos y documentos; el esfuerzo total que requiere la HU justifica que haya obtenido el máximo de 5 puntos.

## HU10: Probabilidad de aceptación de simulación personalizada

Esta Historia de Usuario se estimó con una puntuación de 4 Story Points, y se desarrolló durante 1 día enfocado en el frontend como la creación de estados y creación de fórmula para calcular probabilidad. Como el trabajo realizado consistió en desarrollar la interactividad inmediata en el cliente mediante fórmulas temporales y componentes visuales dinámicos, requiriendo entonces una segunda fase de desarrollo para actualizar endpoints e implementar el algoritmo real con las reglas financieras del banco en cuestión; una calificación de 4 puntos de esfuerzo es una medición precisa y coherente.

# Análisis de HU's no implementadas

## HU07: Tipo de ingreso de datos

Como el esfuerzo radica en construir una ramificación en la interfaz usuaria que permita al usuario seleccionar entre dos opciones, y realizar el redireccionamiento correspondiente (mostrar el formulario manual o la herramienta de escaneo), consideramos que mantener la estimación de 1 punto es preciso y coherente porque no es una tarea compleja o que tome mucho tiempo o que sea urgente.

## HU08: Completar datos faltantes manualmente

La tarea consiste en habilitar un formulario de respaldo que permita editar o rellenar campos vacíos en caso de que el escaneo falle o falten documentos. Dado que este formulario recicla en gran medida los componentes del formulario manual, no es necesario crear una lógica de negocio compleja ni algoritmos nuevos. Es por esto que se mantiene la estimación de 1 punto, pues no es algo urgente ni que tome mucho tiempo.

## HU11: Validación automática de documentos

Reevaluando los criterios de aceptación, creemos que la historia mantiene una alta complejidad técnica. Esto pues, implementar la validación automática requiere desarrollar herramientas capaces de evaluar la legibilidad de un archivo, y verificar la consistencia de los datos extraídos con la información previamente ingresada. También implica un manejo de excepciones en el frontend para alertar sobre documentos faltantes o inconsistentes antes de avanzar. Por el nivel de esfuerzo requerido en validaciones, el puntaje de 4 sigue siendo acertado y coherente con el resto de la escala.