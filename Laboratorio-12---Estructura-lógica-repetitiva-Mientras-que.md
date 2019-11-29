# Desarrollar la miniespecificación y prueba de escritorio de los siguientes ejercicios utilice la estructuras Mientras-que:
# Diseñe una miniespecificación que dé como salida todos los números pares del 2 al 100. Presentar cada número. 
INICIO
       //Declaración de Variables//
        lim,c, i(0-n)
      //Entrada de Datos//
       <<”Ingrese el numero hasta el que se desea que se muestren los números pares”
       >>lim
     //Proceso de Datos//
       Mientras que (c < lim)hacer
       c<-c + 2
       << c
       Fin_Mientras que
FIN
# Diseñe una miniespecificación  que dé como salida número en orden invertido del 25 al 0. Presentar cada número
INICIO
   //Declaración de Variables//
       c,i(0-n)
   //Inicializacion de variables//
      c<-25
  //Proceso de Datos//
     Mientras que (c>=0)hacer
    << lc
    c=c-1
    Fin_MientrasQue
FIN
# Diseñe una miniespecificación para Encontrar el número mayor de N números que ingrese el usuario.
# Diseñe una miniespecificación para resolver lo siguiente: Un vendedor ha realizado N ventas y desea saber cuántas fueron por 10,000 o menos, cuántas fueron por más de 10,000 pero por menos de 20,000, y cuánto fue el monto de las ventas de cada una y el monto global. Realice un algoritmo para determinar los totales.
INICIO
    //Declaracion de Variables//
    val,sumaven1,ven1,sumaven2,ven2,vent,d(0-n)
     c,ven,i(0-n)
   //Inicializacion de Variables//
    val<-0, sumaven1<-0, ven1<-0,sumaven2<-0,ven2<-0,vent<-0,c<-0,ven<-0
   //Entrada de Datos//
    <<Ingrese el número de ventas
    >>ven
   //Proceso de datos//
    Mientras que (c<=ven)hacer
   <<Ingrese el valor de la venta
   >>val
   c=c+1

   Si(val>=10000 )entonces
   sumaven1<-sumaven1 + val
   ven1<- ven1 +1
   SiNo
   Si(val>1000 AND val<2000)entonces
   sumaven2<-sumaven2 + val
   ven2<- ven2 + 1
   Fin_Si
   Fin_MientrasQue
   vent<- ven1 + ven2
   //Salida de datos//
   << “Las ventas mayores a 10000 son: “ +, ven1+ “dólares”
   << “Las ventas mayores a 10000 pero menores a 20000 son:” +,ven2 +, “dólares”
   << “El monto global de las ventas es de:” +, vent +, “dólares”
FIN
# Realice una miniespecificación para leer las calificaciones de N alumnos y de- termine el número de aprobados y reprobados.
INICIO
   //Declaracion de Variables//
   notas,aprob,reprob,d(0-n)
   c,i(o-n)
   //Inicializacion de Variables//
   notas<-0,aprob<-0,reprob<-0,c<-0
   //Entrada de Datos//
   <<”Ingrese el numero de estudiantes”
   >>est

   //Proceso de Datos// 
Mientras que (c<est)hacer
   <<Ingrese el valor de la notas
   >>not
   c=c+1

   Si(not>=28)entonces
   aprob<-aprob+1
   Sino
   reprob<- reprob +1

   Fin_Si
Fin_MientrasQue
  //Salida de Datos//
    << “Hay “ +, aprob +, “estudiantes aprobados”
    << “Hay “ +, reprob +, “estudiantes reprobados”
FIN
# Del Libro de Mancilla, pág. 197, desarrollar los siguientes ejercicios:
## Realizar en PSINT —> Pág. 190, ejercicios: 3.125, 3.126, 3.127


