# Diagrama de contexto

# Argumento de porque no se cambió el Diagrama de contexto

La razón por la que no se cambió


<img src="https://github.com/user-attachments/assets/3ed56696-3ff4-45f0-ad4f-87957f42b7cc" alt="Untitled" width="900"/>

# Actores relevantes
- Cliente de la institución: El actor más relevante. Es quien utilizará la aplicación/sistema de créditos de consumo con el fin de simular o solicitar un crédito en la institución financiera.
- Sistema de préstamos de la institución: Cuando se acepta una solicitud de crédito, se debe activar y registrar en el sistema de préstamos de la institución.
- Sistema de evaluación de riesgo: Es el encargado de aceptar o rechazar la solicitud en base al riesgo que supondría aprobarla. Analiza los antecedentes financieros del cliente, otorgándole un puntaje (scoring). También se consideran factores como el porcentaje del sueldo del cliente que correspondería al monto de las cuotas.
- Analizador de fotos (OCR): Para que el cliente deba rellenar manualmente sus datos lo menos posible, es necesario obtener información a través de fotografías de documentos relevantes para el análisis. De eso se encarga el OCR.
- Entidad certificadora: Si la solicitud de crédito es aceptada, el cliente deberá firmar el contrato y el pagaré de manera digital. Para esto es necesario autenticar su identidad mediante datos biométricos y una firma digital. La entidad certificadora es quien valida dicha firma.
- Banco del cliente: Si el crédito es aprobado, el monto correspondiente debe ser depositado en el banco del cliente.
- Portal de pago: El pago de las cuotas generadas por el préstamo se realizará a través de un portal de pago (ej.: Webpay).
