# Modelo de dominio

<img width="2234" alt="Modelo de dominio NUEVO (1)" src="https://github.com/user-attachments/assets/8d0346e5-24f3-43f3-9501-7c8f362cc02e" />

Se incorporó la nueva entidad "Documento" y nuevos atributos en "Cliente", "Simulación" y "Solicitud" para representar de una manera más coherente la modalidad de simulación personalizada que pidió el cliente.

Entre los nuevos atributos se encuentran:

- En Simulación: tipoSimulación, que corresponde a si es una simulación manual o personalizada; probabilidadAprobación, refiriéndose al porcentaje de aprobación que tendrá una simulación manual respecto de los parámetros asignados; montoRecomendado, plazoRecomendado y cuotaRecomandada, refiriéndose a los valores correspondientes a la oferta personalizada asignada por el simulador.
- En Cliente: se añadió totalDeudasSistemaFinanciero, que tal como su nombre indica, señala el total de deudas que tiene el cliente en distintos bancos o instituciones financieras.
- En Solicitud: modoIngresoDatos, corresponde a si los datos se ingresaron de manera manual o con sistema OCR; estadoValidaciónDocumentos, se refiere a si los documentos son válidos o no, y porcentajeDatosAutocompletados, corresponde a la cantidad de datos necesarios se rellenaron con OCR.
- En Documento: tipoDocumento, se refiere a qué documento es (ej: cotizaciones AFP, cédula identidad, liquidaciones de sueldo); estadoValidación, se refiere a si el documento escaneado es válido o no; archivo, se refiere al tipo de archivo adjuntado (pdf, png...), legible, indica si el documento es legible o no por el OCR.