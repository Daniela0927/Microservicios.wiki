# 1 . Product Service 
Este es el que guarda y maneja los productos.

Guarda los productos en un archivo llamado products.json.

Tiene tres funciones:

createProduct(): Crea un producto nuevo.

getProduct(): Consulta un producto.

updateProduct(): Actualiza un producto.

 Además, cuando se necesita calcular algo (como el precio final con impuestos), este servicio llama a otro servicio externo, el de cálculo.

 # 2. Calculation Service (hecho en Python)
Este servicio recibe datos y hace un cálculo.

Tiene una función: Calculation(data) que devuelve un número (float).

Por ejemplo, puede recibir el precio de un producto y calcular el precio final con impuestos.

¿Cómo se comunican?
El Product Service le manda los datos al Calculation Service usando una solicitud por internet (HTTP con POST).

El Calculation Service hace el cálculo y devuelve el resultado.

En resumen:
El Product Service guarda y administra los productos.

El Calculation Service hace los cálculos necesarios.

¡Trabajan en equipo usando mensajes por internet!