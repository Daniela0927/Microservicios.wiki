![ Diagrama UML ](https://github.com/Daniela0927/Microservicios/blob/109dac42d8518b50ce48a313fd047ad4a22cbe68/unnamed.jpg)
***
# 1.Este es el que guarda y maneja los productos.

Guarda los productos en un archivo llamado products.json.

Tiene tres funciones:

createProduct(): Crea un producto nuevo.

getProduct(): Consulta un producto.

updateProduct(): Actualiza un producto.

# 2. Calculation Service 
Este servicio recibe datos y hace un cálculo.

Tiene una función: Calculation(data) que devuelve un número (float).

puede recibir el precio de un producto y calcular el precio final con impuestos.

 ¿Cómo se comunican?
El Product Service le manda los datos al Calculation Service usando una solicitud por internet (HTTP con POST).

El Calculation Service hace el cálculo y devuelve el resultado.
El Product Service guarda y administra los productos.
El Calculation Service hace los cálculos necesarios.