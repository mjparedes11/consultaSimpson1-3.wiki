# Trabajo de consulta
## funciones de orden superior
* Aplicar los conocimientos sobre funciones de orden superior
* Enviar una función como parámetro

Uno de los métodos de integración numérica se denomina Simpson 1/3

![image](https://github.com/user-attachments/assets/2c4a5a88-5c0d-4857-b46a-e9313b7225f9)

donde:

![image](https://github.com/user-attachments/assets/01aa983c-4fc2-4e52-9a33-3ab0628d2783)

A nivel de escala se representa de la siguiente forma:

`def integracion (f: Int => Double, a:Int, b:Int): Double = (b-a)*((f(a)+4*f((a+b)/(2))+f(b))/6)`

donde los parámetros que recibe la función son: una función que recibe un valor Int y retorna un Double. `f: Int => Double` y dos valores de tipo Int  `a: Int, b: Int`

un ejemplo de función definida que se puede enviar como parámetro de la función "integración"

![image](https://github.com/user-attachments/assets/7219be08-7cb2-4d3e-8d2d-ca7fa24d64a0)

que en scala se represneta de la siguiente forma:

`def f1 (x:Int): Double = -math.pow(x,2)+8*x-12`

Para ejecutar esta función se la enviaremos como parámetro a la función integración que a su vez nos permite evaluarla en los límites de la función dada.

`integracion(f1,3,5)`

Resultado:

![image](https://github.com/user-attachments/assets/3fc25e4c-3911-461e-acc9-911b8215f6b4)

al ejecutar se obtiene un valor real de la resolución de la integral, pero se tiene un valor esperado aproximado 7.33 , para ver el error aproximado entre ambos valores se plantea la siguiente formula:

![image](https://github.com/user-attachments/assets/07b4f7c6-8b26-4d4b-ab30-b97c08f74187)

Para ejecutarla dentro de escala se planteó el siguiente código:

`val err_aprox: (Double,Double)=> Double = (e: Double, o: Double) => math.abs(e - o)`

err_aprox es un valor de tipo de datos función que recibe dos valores `Double` y retorna un `Double`, en este caso tambipén utilizamos la función  `math.abs` que devuelve el valor absoluto de un valor decimal.

Ejecución de err_aprox:

`err_aprox(integracion(f1,3,5),7.33)`

y obtenemos el siguiente resultado:

![image](https://github.com/user-attachments/assets/f7ea086b-0820-4ae7-b850-5f0a05bcb122)

