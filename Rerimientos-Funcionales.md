Registrar nuevos productos (nombre, código único, precio unitario, cantidad disponible)
***


Consultar información de productos existentes> 
***


Actualizar información de productos (precio o cantidad)
***


Persistencia básica de datos (simulada con archivos JSON)
***


Servicio de Cálculo (Python):> 
***


Recibir solicitudes HTTP con datos de producto (precio y cantidad)
***


Calcular el valor total (precio unitario × cantidad disponible)
***


Devolver el resultado del cálculo> 
***


Comunicación entre servicios:> 
***


Cuando se actualice precio o cantidad en el Servicio de Productos, este debe enviar los datos al Servicio de Cálculo
***


El Servicio de Productos debe actualizar el campo "valor total" con la respuesta recibida
***


