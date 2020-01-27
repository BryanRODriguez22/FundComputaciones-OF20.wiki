  

**Ejercicios del Libro de Mancilla pag 268.**
  

**Ejercicios propuestos 4.4**
  

**11. Escriba un algoritmo que calcule la suma de los elementos de la diagonal principal de una matriz n × n.**
  

Inicio
        

      i;j;n;suma,i[n-n]
        

      suma<-0;n<-0
        

      <<ingrese el tamaño de la matriz
        

      >>n
        

      matriz[n][n],i[n-n]
        

      para (i=0;i<=n;i++)hacer
          

         para (j=0;j<=n;j++)hacer
            

                 << "Ingrese el elemento de la matriz [" + (i+1) + "," + (j+1) + "]: "
                 

                     matriz[i][j]
          

         fin_para
        

       fin_para
        

       para (i=0;i<=n;i++)hacer
          

             para (j=0;j<=n;j++)hacer
            

                  si (i==j)entonces
             

                     suma<-suma+ matriz[i][j]
            

                  fin_si
          

              fin_para
        

          fin_para
        

          <<"la suma de la diagonal principal es: "+suma
      

Fin
  

**12. Escriba un algoritmo que permita sumar el numero de elementos positivos y negativos de una matriz de m × n.**
  

***Entrada:*** −1 2 3 4 5 −1 6 7 8 9 −1 1 2 3 4 −1 
  

***Salida:***
  

La suma de los Números Positivos es 54. 
  
La suma de los Números Negativos es −4.
  

Inicio
          

        i,j,n,m,neg,pos,i[n-n],
          

        matriz[n][n],i[o-n]
          

        n<-0,m<-0,neg<-0,pos<-0
          

        <<ingrese el numero de filas
          

        >>n
          

        <<ingrese el numero de columnas
          

        >>m
          

           para(i=0;i<n;i++)hacer
            

              para (j=0;j<m;j++)hacer
             

                 << "Ingrese el elemento de la matriz [" + (i+1) + "," + (j+1) + "]: "
             

                 >> matriz[i][j]
            

              fin_para
          

            fin_para
          

            para(i=0;i<n;i++)hacer
             

                para (j=0;j<m;j++)hacer
               

                    si (matriz[i][j]<0)entonces
                

                         neg=neg+ matriz[i][j]
               

                    sino
                

                         pos=pos+ matriz[i][j]
               

                    fin_si
             

              fin_para
           

           fin_para
         

             <<la suma de los numeros positivos es: +pos
         

             <<la suma de los numeros negativos es: +neg
        

Fin
  

**15. Una matriz m × m es simetrica si sus elementos satisfacen aij = aji. Realice un algoritmo que determine si una matriz es o no simetrica.**
  

***Entrada:*** 1 2 3 4 2 1 2 3 3 2 1 2 4 3 2 1 
  

***Salida:*** La matriz SI es simetrica.