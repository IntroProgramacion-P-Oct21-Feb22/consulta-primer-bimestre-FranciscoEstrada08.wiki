# Conceptos
Es un lenguaje de programación versátil multiplataforma y multiparadigma que se destaca por su código legible y limpio. Una de las razones de su éxito es que cuenta con una licencia de código abierto que permite su utilización en cualquier escenario. Esto hace que sea uno de los lenguajes de iniciación de muchos programadores siendo impartido en escuelas y universidades de todo el mundo. Sumado a esto cuenta con grandes compañías que hacen de este un uso intensivo. Tal es el caso de Google, Facebook o Youtube, ya que permite, entre otras de sus características la automatización de procesos y ejecución de tareas en tanto en entorno cliente como servidor.

Python es ideal para trabajar con grandes volúmenes de datos ya que, el ser multiplataforma, favorece su extracción y procesamiento, por eso lo eligen las empresas de Big Data. A nivel científico, tiene una gran biblioteca de recursos con especial énfasis en las matemáticas para aspirantes a programadores en áreas especializadas. Y si esto fuera poco, es posible crear videojuegos aunque no es tan eficiente como Java o C#.

Python nació a principios de los 90 y, en un inicio, fue desarrollado como un hobby por Guido Van Rossum, un ingeniero holandés que trabajaba en ese momento en el CWI de Amsterdam, el Centro de Investigación de Ciencias de la Computación holandés y como curiosidad el nombre elegido, Python, fue tomado del grupo cómico británico Monty Python, del que Guido era un gran fan.
(Robledano, 2019)
# Ventajas
**Simplificado y rápido:** Este lenguaje simplifica mucho la programación, es un gran lenguaje para scripting.

**Elegante y flexible:** El lenguaje ofrece muchas facilidades al programador al ser fácilmente legible e interpretable.

**Programación sana y productiva:** Es sencillo de aprender, con una curva de aprendizaje moderada. Es muy fácil comenzar a 
programar y fomenta la productividad.

**Ordenado y limpio:** es muy legible y sus módulos están bien organizados.

**Portable:** Es un lenguaje muy portable. Podemos usarlo en prácticamente cualquier sistema de la actualidad.

**Comunidad:** Cuenta con un gran número de usuarios. Su comunidad participa activamente en el desarrollo del lenguaje.
(Robledano, 2019)
# Desventajas
**Velocidad lenta:** Debido a que Python es un lenguaje interpretado, toda su velocidad será más lenta que la de C y C ++, pero para los usuarios, la velocidad de la máquina es insignificante. Debido a que el usuario no puede sentir esta diferencia de velocidad, no afecta el uso. Dado que la configuración actual del hardware es muy alta, básicamente no hay impacto, a menos que algunos programas en tiempo real puedan verse afectados, pero existen soluciones que pueden integrarse en los programas en C.

**El código abierto de Python:** es que el lenguaje Python no se puede cifrar, pero el mercado interno actual está puramente escrito por software y se vende cada vez menos a los clientes. Los sitios web y las aplicaciones móviles no requieren código fuente para los clientes, por lo que el problema es Problema. Con el tiempo, muchas compañías de software nacionales, especialmente compañías de juegos, han comenzado a usar Python a gran escala.

**Sangría forzada:** Si tienes experiencia en programación en otros lenguajes, como C o Java, la sangría forzada de Python te hará sentir muy incómodo al principio. Pero si está acostumbrado a la sintaxis de sangría de Python, la encontrará muy elegante.

**Declaración de una sola línea:** Debido a que Python no puede escribir un punto y coma al final, solo puede haber una declaración por línea, y en muchos casos el programa no puede escribirse como una línea, como import sys; for i in sys.path: print i Aquí solo se introduce la escritura de una línea de código). Es posible que otros códigos no tengan esta limitación. Puede completar fácilmente un programa simple debajo del shell. No necesita escribir el programa en un archivo .py como Python. (Para muchos usuarios, esto no es una limitación) Esto puede considerarse una deficiencia, pero es realmente trivial. Para alguien que realmente se preocupa por la simplicidad del código, tómalo.
(programmerclick,2018)
# Empresas que usan python
1. Instagram
2. Facebook
3. Spotify
4. Quora
5. Amazon
6. Netflix
7. Stripe
8. DropBox
9. Reddit
10. Platzi
# Procesos de instalación
1. Ingresa a la dirección URL del sitio de Python es: https://www.python.org/
2. Debes ir al apartado de Downloads, donde debes seguir el link sombreado en azul Python 3.7.x:
3. En el link que se abre, deberás ir a la sección Files. Donde se muestran todas las versiones de python para distintas plataformas y sistemas operativos. Se puede observar una pantalla como lo siguiente:
4. En este apartado deberemos elegir Windows x86 executable installer (32 bits), o Windows x86-64 executable installer, dependiendo de si tu computadora es de 64 bits o 32 bits.
5. Una vez descargado, ejecutamos el instalador. No olvidar marcar la casilla que dice: Añadir Python 3.7 al Path.
6. Elegir donde queremos que se instale python
7. Luego, dar click en Instalar Ahora (Install Now).
8. Listo! Ahora puede usar python
# Realizar algunos ejemplos con lenguaje Python
### Escribir un programa que muestre por pantalla la cadena ¡Hola Mundo!.
print("¡Hola Mundo!")
### Escribir un programa que pregunte el nombre del usuario en la consola y después de que el usuario lo introduzca muestre por pantalla la cadena ¡Hola <nombre>!, donde <nombre> es el nombre que el usuario haya introducido.
nombre = input("Introduce tu nombre: ")
print("¡Hola " + nombre + "!")
### Escribir un programa que pregunte el nombre del usuario en la consola y un número entero e imprima por pantalla en líneas distintas el nombre del usuario tantas veces como el número introducido.
nombre = input("¿Cómo te llamas? ")
n = input("Introduce un número entero: ")
print((nombre + "\n") * int(n))
### Escribir un programa que pida al usuario un número entero y muestre por pantalla si es par o impar.
n = int(input("Introduce un número entero: "))
if n % 2 == 0:
    print("El número " + str(n) + " es par")
else:
    print("El número " + str(n) + " es impar")
### Escribir un programa que pregunte al usuario una cantidad a invertir, el interés anual y el número de años, y muestre por pantalla el capital obtenido en la inversión cada año que dura la inversión.
amount = float(input("¿Cantidad a invertir? "))
interest = float(input("¿Interés porcentual anual? "))
years = int(input("¿Años?"))
for i in range(years):
    amount *= 1 + interest / 100 
    print("Capital tras " + str(i+1) + " años: " + str(round(amount, 2)))
### Escribir un programa que pregunte al usuario su edad y muestre por pantalla todos los años que ha cumplido (desde 1 hasta su edad).
age = int(input("¿Cuántos años tienes? "))
for i in range(age):
    print("Has cumplido " + str(i+1) + " años")
# Bibliografia
https://blog.facialix.com/las-10-principales-empresas-de-tecnologia-que-utilizan-python-en-sus-productos/
https://programmerclick.com/article/4971200070/
https://openwebinars.net/blog/que-es-python/
https://aprendeconalf.es/docencia/python/ejercicios/


