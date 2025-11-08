En esta página se deberá documentar la forma en que se utilizará la API (en el contexto del escenario relevante identificado en la realización del prototipo).

## API OCR

La API para OCR utiliza la API Document AI de Google Cloud para el OCR.

Por ahora solo cuenta con una función, que es para obtener los datos de la parsona a través de una foto del carnet:

**quickstart**(encodedImage, mimeType)

### Parámetros: 
- **encodedImage**: La imagen/documento codificado en base 64.
- **mimeType**: El tipo de archivo (mimeType), debido al uso de la API de Google, solo soporta PDF, GIF, TIFF, JPEG, PNG, BMP y WEBP, con un peso máximo de 20 MB.

### Retorno

Devuelve un arreglo datosExtraidos[tipo], donde los tipos son:
- APELLIDOS
- FECHA_DE_NACIMIENTO
- FECHA_DE_VENCIMIENTO
- NACIONALIDAD
- NOMBRES
- RUN

### Uso de la API en Node.js

Con un buffer del archivo, podemos preparar la llamada a la función de la siguiente manera:
```
const fileBuffer = req.file.buffer;
const mimeType = req.file.mimetype;
const encodedImage = fileBuffer.toString('base64');
        
//Llamamos la funcion del OCR
const datosExtraidos = await quickstart(encodedImage, mimeType);
```

## API-SIMULACIÓN:

Centraliza la lógica de amortización y tarifación del crédito. Su función es recibir los parámetros deseados por el cliente, como el monto, el plazo y la tasa; y devuelve los resultados del cálculo financiero.

## ENDPOINT Simular Crédito

* Ruta: /api/v1/simulacion
* Método: POST
* Tipo de acceso: Público (sin autenticación requerida para la simulación)
* Puerto Externo: 4000 (Configurado en docker-compose.yml)

### Parámetros:

El cliente (Frontend) debe enviar un objeto JSON con los parámetros seleccionados en la interfaz.

* monto: Monto principal del préstamo solicitado (en CLP).
* plazo: Número total de cuotas (meses) para el pago.
* taza: tasa de interés mensual nominal (ej. 1.5 es 1.5%).

### retorno:

La API devuelve los resultados del cálculo, incluyendo un identificador único para la transacción.

* id_simulacion: ID único de la simulación generada. Esto es **crucial** para vincular esta simulación con la posterior Solicitud de Crédito.
* cuota_mensual: Valor de la cuota mensual calculada (redondeado).
* total_pagado: Costo total final del crédito (monto + intereses).
* intereses_totales: Monto total de intereses pagados durante el plazo.