# Evaluación de Riesgo

## 1. Descripción:

- Como cliente
- Quiero solicitar un crédito y recibir un resultado automático basado en un scoring de riesgo
- Para saber si mi solicitud fue aprobada.

## 2. Criterios de aceptación:

### Criterio 1:
Dado la solicitud enviada y datos sobre el cliente, cuando el sistema evalúa el riesgo, entonces se produce un resultado numérico de 0 a 100 (scoring).

### Criterio 2:
Dado un puntaje mínimo requerido para realizar el préstamo, cuando el sistema genera el resultado y este es menor al mínimo, entonces la solicitud queda en estado “rechazada” y se registra la razón de rechazo.

### Criterio 3:
Dado un puntaje mínimo requerido para realizar el préstamo, cuando el sistema genera el resultado y este es igual o mayor al mínimo, entonces la solicitud queda en estado "aprobada".

## 3. Valor de la HU para el negocio:

La historia de usuario es importante porque el determinar si aprobar o rechazar la solicitud a través del scoring permite que los clientes no se sobreendeuden, midiendo la capacidad de pago del solicitante y asegurándose que el monto de pago lo pueda cubrir. Además, previene que posibles clientes morosos puedan recibir préstamos, reduciendo el riego de la institución.

## 4. Diagrama de secuencia:

Escenario: Funciona todo de forma correcta

<img width="1040" height="840" alt="Evaluación de riesgo (1)" src="https://github.com/user-attachments/assets/1f564600-313e-4b51-9cbe-4b6fe9e21710" />
