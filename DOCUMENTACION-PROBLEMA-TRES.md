# PRÁCTICA TESTING 2021-2022 TERCER PROBLEMA
El objetivo de esta practica ha sido instalar el entorno de pruebas, compuesto por Junit, JaCoCo y Surefire, integrándolo en el proyecto Maven que hemso creado. 
## PROCEDIMIENTO
Para poder realizar la practica debemos tener una serie de requisitos. Lo primero es tener eclipse y maven instalado, que para poder realizar practicas anteriores ya deberíamos de tenerlo. 

Una vez instalado lo necesario vamos a crear proyecto Maven, donde se nos genera dos carpetas src/main/java y src/test/java en las que introduciremos nuestro código, y el código de testing respectivamente. Además, se generará el pom, donde incluiremos los plugins de los reportes del proyecto de Maven, de Surfire y de JaCoCo. Una vez hecho esto debemos ejecutar el proyecto, hacemos click derecho en el proyecto, buscamos la opción "Run as", Maven clean, y después volvemos a hacer un "Run as", Maven build. Con esto se nos genera en la carpeta target la carpeta site donde encontramos todos los reports con la información de los test.

Para poder generar el código con las funcionalidades pedidas se siguió el enunciado propuesto, en nuestro caso se nos otorgaban 3 tablas por lo que dividimos el código en 3 métodos donde el 3 llamaba a los dos primeros para poder funcionar. Se trata de unas tablas que nos permitían evaluar distintos aspectos de una empresa y asignarles un nivel de calidad. Para realizar las tablas hemos usado numerosos condicionales, de esta forma asignamos un valor a unos rangos que toman los parámetros de entrada. A la hora de realizar las condiciones de la tabla de la calidad global, nos hemos dado cuenta que nunca se puede llegar a un nivel superior a 3, por lo que comentándolo con el profesor hemos decidido que si la mantenibilidad y la adecuación funcional es 4, por lo tanto la calidad global es 4. También queríamos modificar el código de tal forma que también se pudiera alcanzar una calidad global de 5, pero decidimos no realizar ese cambio ya que, como vimos en teoría, no hay ninguna empresa que lo haya conseguido. 

Una vez hecho el código pasamos a programar los test. Para los tests hemos decidido seguir los casos de prueba each use. Para poder comprobar si esta funcionando bien el código se debe evaluar una condición verdadera y una falsa y ver que los resultados obtenidos son iguales a los resultados esperados. Como ya henos comentado muchos de los condicionales son rangos, por ejemplo, x>10 y x<20 entonces se deben comprobar verdadero y falso para cada uno, pero al ser un rango, hay condiciones que coinciden. Para el ejemplo, debemos probar un valor menor a 10, lo que hace falso esa parte del condicional, un valor mayor a 10, que si observamos, podemos poner uno menor a 20 y hacer tanto verdadero el mayor a 10 y menor el menor a 20, y un valor mayor a 20 con lo que haríamos falso el menor a 20. Con 3 pruebas comportaríamos el condicional. Por cada comprobación que queramos hacer, por ejemplo valor menos que diez, creamos un método y con la función assertEquals(valorEsperado,valorObtenido) evalúa que coinciden ambos valores. En la siguientes fotos vemos uno de los condicionales del código, y los test que hemos realizado para comprobarlo. 

CONDICIONAL

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/condicional.png?raw=true "CONDICIONAL")

TESTS CONDICIONAL

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/testcondicional.png?raw=true "TESTS CONDICIONAL")

## RESULTADOS
Hemos realizado el proceso anteriormente explicado para todos los condicionales, obteniendo un 100% de cobertura tanto en el código en general como en el main como podemos apreciar en las dos primeras imágenes. En la ultima imagen podemos ver todos los casos de test.

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/jacoco.PNG?raw=true "COBERTURA 100%")

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/jacocoMain.PNG?raw=true "MAIN 100%")

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/surefireTests.PNG?raw=true "TEST CASES")

Además, hemos añadido al index cierta información adicional, en la pantalla inicial, en el About, se ha añadido a que se dedica la empresa, y un hiper vinculo en la parte inferior derecha que lleva a la ESI. También, se ha añadido la información del equipo, nombres completos, dirección de correo y rol que ha desempeñado.

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/About.PNG?raw=true "ABOUT")

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/Team.PNG?raw=true "TEAM")

También hemos añadido información al Project Summary, el nombre del proyecto, una descripción del mismo, el nombre de la escuela y un enlace al misma e información sobre el grupo.

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/Resumen.PNG?raw=true "TEAM")

Por ultimo encontramos el Sufire Report, donde vemos el numero de test, la tasa de acierto, el tiempo que ha tardado, etc.

![alt text](https://github.com/Lauramc13/ISO2-2022-Testing-P3/blob/main/FOTOS%20REPORT/Surefire1.PNG?raw=true "SUFIRE REPORT")

Con esto queda concluida esta practica habiendo comprobado todo el código y observando que funciona correctamente. En la carpeta eclipse-workspace2/Testing se encuentra el proyecto Maven con todo lo necesario para que este funcione incluidos los códigos y los test, y en la carpeta FOTOS REPORT se encuentran todas las imagenes adjuntas a esta wiki.
