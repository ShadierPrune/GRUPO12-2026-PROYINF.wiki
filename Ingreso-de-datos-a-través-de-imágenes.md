# Nombre de la Historia: Ingreso de datos a través de imágenes

# 1. Descripción: 

- **Como**: Cliente

- **Quiero**: Poder ingresar datos a través de imágenes en los formularios

- **Para**: No escribir toda la información a mano y perder tiempo

# 2. Conversación:

- En caso de lectura errónea, que se pida volver a sacar fotografía.

# 3. Criterios de Aceptación:

Criterio 1
- **Dado**: Un cliente cuyas imágenes no son leídas bien,
- **Cuando**: está completando el formulario de la solicitud,
- **Entonces**: el sistema deberá pedir que reenvie la imagen.

Criterio 2
- **Dado**: Un cliente que envía la imagen de cierto documento,
- **Cuando**: está completando el formulario de la solicitud,
- **Entonces**: el sistema actualiza el formulario, mostrándole la información recuperada de la imágen del documento.

Criterio 3
- **Dado**: Un cliente que no puede sacar fotografías,
- **Cuando**: está completando el formulario de la solicitud,
- **Entonces**: el sistema permite completar el formulario rellenando los campos con texto.

# 4. Valor de la HU para el negocio

El valor aportado por esta Historia de Usuario está relacionada con la digitalización de los procesos correspondientes para el Préstamo de Consumo. Esta HU presenta un requisito para que el sistema cumpla con los objetivos planteados anteriormente. El cliente especificó que esperaba esta funcionalidad.

# 5. Diagrama de Secuencia

Escenario: El cliente intenta usar una imagen para registrar sus datos, en caso de falla los ingresa a mano.

![HU análisis y diseño de software](https://github.com/user-attachments/assets/5b4b0bfd-9e57-42b8-b362-4349b86420d6)
