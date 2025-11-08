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