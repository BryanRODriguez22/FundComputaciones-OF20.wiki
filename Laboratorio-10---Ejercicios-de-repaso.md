# CORRECCIÓN EXAMEN PARCIAL.
**21.Realice la representación del siguiente dominio.**
  

Representar una clave de 13 dígitos, 5 son letra, y 8 número a excepción de los números 3 ,5 y 7.

  

clave=[(5)(A-Z)(a-z),(8)((O-n)(¡3,5,7))]

  

**22.Resuelva las siguientes expresiones paso a paso por orden de procedencia.**
  

{¬[(10/2) v (20*30(5+15-2)>2*4)]^[3*3 > 4*4*4]}
  

{¬[(5) v (600(18) > 8)] ^ [9 > 64]}
  

{¬[(5) v (10800) > 8] ^ [ F ]}
  

{¬[ V ] ^ [ F ]}
  

{[ F ] ^  [ F ]}
  

{ F}

  

**23.Identifique las variables del siguiente enunciado y desarrollar, algoritmos orientado a datos, miniespecificación y prueba de escritorio del siguiente ejercicio.**
  

Una librería vende libros bajo las siguientes condiciones: si el cliente es tipo 1 (docente) se le descuenta el 30 % , si el cliente es el tipo 2(estudiante) se le descuenta el 20 % y si el cliente es de tipo 3 se le descuenta el 10%. Cuando el cliente realiza la compra, se debe ingresar: el nombre del cliente (1,2,3), la cantidad de libros y el costo del libro. Al final del proceso se debe presentar: nombre del cliente, total a pagar, y neto a pagar.
  

![TABLA](https://github.com/BryanRODriguez22/FundComputaciones-OF20/blob/master/Examne/TABLA%2023.png)
  

INICIO
  

//Declaración de Variables//
  

re1,re2,re3,lib,unit,total,subtotal,d(0-n)
  

can,i(o-n)
  

tipo,(1,2,3)
  

nomb,x(30)
  

//Inicializacion de Variables//
  

re1 <- 0
  

re2 <- 0
  

re3 <- 0
  

lib <- 0
  

unit <- 0
  

total <- 0
  

subtotal <- 0
  

can <- 0
  

tipo <- 0
  

//Entrada de Datos//
  

<<Ingrese su nombre
  

>>nom
  

<<Ingrese el tipo de cliente
  

>>tipo
  

<<Ingrese la cantidad de libros
  

>>can
  

<<Ingrese el costo por libro
  

>>unit
  

//Proceso de Datos//
  

![23](https://github.com/BryanRODriguez22/FundComputaciones-OF20/blob/master/Examne/EJERCICIO%2023.png)
  

FIN
  

Realizar la prueba de escritorio con los siguientes datos de entrada:
  

***Nombre del cliente: Luis Perez***
  

***Tipo de cliente: tipo 2***
  

***Cantidad de Libros: 12***
  

***Costo por libro : 8 dolares.***

  

**24.Analice, desarrolle la miniespecificacion y realice una prueba de escritorio para el siguiente ejercicio.**
  

El director de una escuela esta organizando un viaje de estudios, y requiere determinar cuanto debe cobrar a cada alumno y cuanto debe pagar a la compañia de viajes por el servicio.La forma de cobrar es la siguiente: si son 100 alumno o mas, el costo por cada alumno es de $65; de 50 a 99 alumnos, el costo es de $70; de 30 a 49, de $95, y si son menos de 30, el costo de la renta del autobus es de $4000, sin importar el numero de alumnos.
  

***Salida: Presentar el pago a la compañia de autobuses y lo que debe pagar cada alumno por el viaje***
  

INICIO
  

//Declaración de variables//
  

est,boleto,bus,i(0-n)
  

//Inicializacion de Variables//
  

est <- 0
  

boleto <- 0
  

bus <- 0
  

//Entrada de Datos//
  

<<Ingrese el numero de estudiantes
  

>>est
  

//Proceso de Datos//
  

![24](https://github.com/BryanRODriguez22/FundComputaciones-OF20/blob/master/Examne/EJERCICIO%2024.png)
  

FIN

  

**25.Analice, desarrolle la miniespecificacion y realice una prueba de escritorio para el siguiente ejercicio.**
  

Dado el numero que se ingresa por el teclado se debe verificar si el numero es : (a) par o impar ,(b) positivo o negativo.
  

***Datos de entrada: -5***
  

***Salida: El numero -5 es impar***
  

***El numero -5 es negativo***
  

INICIO
  

//Declaracion de variables//
  

num,i(0-n)
  

//Inicializacion de Variables//
  

num <- 0
  

  

//Entrada de Datos//
  

<<Ingrese el numero a comprobar
  

>>num
  

//Proceso de Datos//
  

![25](https://github.com/BryanRODriguez22/FundComputaciones-OF20/blob/master/Examne/EJERCICIO%2025.png)
  
FIN


