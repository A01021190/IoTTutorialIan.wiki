
Como tal, OpenMP no es un programa que se instala sino que se habilita desde un compilador. La manera en la que yo lo uso en Windows 10 es mediante el entorno de Linux que la tienda Microsoft nos da con Ubuntu. 

1. Descargamos el entorno Ubuntu de la tienda Microsoft.
2. El entorno funciona como un command line de linux por lo que realizamos los pasos de linux. Escribimos las siguientes lineas:
* sudo apt update
* sudo apt install build-essential
Eso instala el compilador gcc que es lo que usaremos para OpenMP. Ahora simplemente usamos el comando gcc -fopenmp y el nombre del programa y OpenMP sera habilitado al compilarlo.
3.  Disfruta!

