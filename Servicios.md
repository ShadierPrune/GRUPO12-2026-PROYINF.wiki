# API OCR

Se utiliza la API Document AI de Google Cloud para el OCR.

Por ahora solo cuenta con una función, que es para obtener los datos de la parsona a través de una foto del carnet:

- Ruta: /ocr
- Temporalmente está en el puerto 3000

## **quickstart**(encodedImage, mimeType)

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

# API-SIMULACIÓN:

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

### Retorno:

La API devuelve los resultados del cálculo, incluyendo un identificador único para la transacción.

* id_simulacion: ID único de la simulación generada. Esto es **crucial** para vincular esta simulación con la posterior Solicitud de Crédito.
* cuota_mensual: Valor de la cuota mensual calculada (redondeado).
* total_pagado: Costo total final del crédito (monto + intereses).
* intereses_totales: Monto total de intereses pagados durante el plazo.

# API Scoring (Evaluación de Riesgo)

Este servicio simula la conexión con un Buró de Crédito (similar a Equifax o CMF) y actúa como un **Motor de Decisión**. Su función es consultar los antecedentes financieros de una persona y aplicar una fórmula de riesgo para aprobar o rechazar una solicitud.

*   **Ruta base:** `/api/scoring`
*   **Puerto:** 3000 (Servicio `app` en Docker)

## ENDPOINT: Consultar Scoring

Obtiene la información financiera de un cliente basada en su RUT y calcula su puntaje crediticio en tiempo real.

*   **Ruta:** `/api/scoring/:rut`
*   **Método:** `GET`
*   **Tipo de acceso:** Público (interno del sistema).

### Parámetros

Se debe enviar el RUT directamente en la URL (Path Parameter).

*   **rut**: El identificador único del cliente (Ejemplo: `1-1`, `2-2`).

### Retorno

Devuelve un objeto JSON dividido en dos secciones: `cliente` (datos del buró) y `analisis` (resultado del cálculo).

**Ejemplo de respuesta exitosa (JSON):**

```json
{
  "cliente": {
    "rut": "1-1",
    "nombre": "Juan Perfecto",
    "ingreso": 1500000,
    "deuda": 200000,
    "antiguedad": 24,
    "morosidad": false
  },
  "analisis": {
    "score": 970,
    "estado": "APROBADO",
    "detalles": [
      "Capacidad de pago: +650 pts",
      "Antigüedad laboral: +240 pts"
    ]
  }
}
```

**Códigos de estado:**
*   `200 OK`: Consulta exitosa.
*   `404 Not Found`: El RUT no existe en la base de datos simulada.
*   `500 Internal Server Error`: Error de conexión con la base de datos.

---

## Lógica del Cálculo (Motor de Riesgo)

El sistema utiliza una fórmula personalizada para determinar el riesgo, generando un puntaje entre **0 y 1000**.

1.  **Puntaje Base:** Todo cliente parte con **300 puntos**.
2.  **Morosidad (DICOM):** Si el cliente tiene deuda morosa vigente (`morosidad: true`), el puntaje cae automáticamente a **0** y el estado es **RECHAZADO**.
3.  **Capacidad de Pago:** Se calcula el "Ingreso Disponible" (`Ingreso - Deuda`).
    *   Por cada **$10.000** pesos libres, se suman **5 puntos**.
4.  **Estabilidad Laboral:** Se premia la antigüedad en el empleo.
    *   Se suman **10 puntos** por cada mes de antigüedad.

**Criterio de Aprobación:**
*   Si el puntaje final es **650 o superior** → `APROBADO`.
*   En caso contrario → `RECHAZADO`.

---

## Datos de Prueba (Simulación DB)

La base de datos se inicializa automáticamente con los siguientes casos para pruebas:

| RUT | Perfil | Resultado Esperado | Razón |
| :--- | :--- | :--- | :--- |
| **1-1** | Ideal | **APROBADO** | Alto ingreso libre y buena antigüedad. |
| **2-2** | Endeudado | **RECHAZADO** | Ingresos altos pero mucha deuda (Poca capacidad de pago). |
| **3-3** | Moroso | **RECHAZADO** | Tiene marca de morosidad (DICOM). |
| **4-4** | Junior | **VARIABLE** | Gana poco pero sin deuda. Depende de su antigüedad. |

---

### Ejemplo de uso en Frontend (JavaScript)

```javascript
const rut = "1-1";
const response = await fetch(`http://localhost:3000/api/scoring/${rut}`);
const data = await response.json();

if (data.analisis.estado === 'APROBADO') {
    console.log("¡Felicidades! Crédito pre-aprobado.");
} else {
    console.log("Lo sentimos, su scoring es insuficiente.");
}
```