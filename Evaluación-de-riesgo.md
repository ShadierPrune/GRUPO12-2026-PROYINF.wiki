# Evaluación de Riesgo

descripción:

Como sistema de evaluación de riesgo, quiero recibir la solicitud y calcular su scoring, para determinar si aprobarla o rechazarla.

criterios de aceptación:

Dado la solicitud enviada y datos sobre el cliente, cuando el sistema la procesa, entonces se produce un resultado de 0 a 100 (scoring) y devuelve el resultado (aprobado/rechazado) a la plataforma.

Dado que el puntaje está por debajo del mínimo requerido para realizar el préstamo, cuando el sistema genera el resultado, entonces la solicitud queda en estado “rechazada” y se registra la razón de rechazo.

Explicación de importancia:

La historia de usuario es importante porque el determinar si aprobar o rechazar la solicitud a través del scoring permite que los clientes no se sobreendeuden, midiendo la capacidad de pago del solicitante y asegurándose que el monto de pago lo pueda cubrir. Además, previene que posibles clientes morosos puedan recibir préstamos, reduciendo el riego de la institución.
