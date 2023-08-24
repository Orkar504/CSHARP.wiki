## El Mítico "Hola mundo"

En la programación tenemos una práctica simple pero bien bonita, lo que se le conoce como el *Hola mundo*. 
La sintaxis para lograr que la computadora nos hable en C# es la siguiente:
```
Console.WriteLine("Hola Mundo");
```
Esta instrucción simple pero maravillosa nos permite hablar que la computadora nos hable, le decimos al mundo **HOLA** estoy aqui a través del código. ¡¡¡Es fascinante podemos hacer que una computadora hable!!! 

<br></br>
El siguiente código es un ejemplo de implementar el 
> Console.WriteLine("Hola Mundo");
```
using System;


namespace CSHARP //El "CSHARP" es el nombre del Proyecto
{
    internal class Programa //Programa es el nombre del archivo .cs
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hola Mundo");
        }
    }
}

```

> Hola Mundo


Utilizamos System para poder ejecutar los comandos como Console.
El namespace representa el nombre de nuestro proyecto en este caso **CSHARP**, el nombre **Programa**  En la clausa de internal class  es el nombre del Programa.
Utilizamos Static void Main para indicar que esta método es el principal en ejecutar al momento ejecutar nuestro Proyecto.

Este programa no enseña lo que es imprimir en consola, como mostrarle al usuario a través de una consola como utilizar esto para futuros proyectos que iremos indagando a través de este repositorio de github.com/@Orkar504 para que así logremos comprender e implementar c# en nuestra programación.
 
 <br></br>
 **¡Ahora empezaremos con la aplicación!**

 ## Una conversación unilateral 
 El siguiente programa tratará de simular que una computadora nos esta contando algo, ya sea algo simple como fui a la tienda o algo mas complejo como una pequeña historia. 
 Así que empezemos :)

 ### Cambios a realizar :o
 Bien indagaremos acerca de los cambios a realizar para que en el futuro del proyecto no tengamos inconvenientes.
 Primero realizaremos estos cambios sin explicación y a medidad que avancemos en este proyecto los iremos describiendo poco a poco.

 Bien crearemos un nuevo archivo .cs llamado:
 > Principal.cs

 Este Main haremos los llamados para todos los futuros programas y tendra la siguiente sintaxis:

 ```
using System;

namespace CSHARP //El "CSHARP" es el nombre del Proyecto
{
    internal class Principal //"Programa" es el nombre del archivo .cs
    {
        static void Main(String[] args) //El static void Main es para indicar que esta función se ejecutará primero cuando se ejecture el programa
        {
            /*Codigo*/
        }
    }
}

 ```

 Con esto completo, realizaremos varios cambios en el archivo .cs llamado:
 > Programa.cs
 ```
 using System;

namespace CSHARP //El "CSHARP" es el nombre del Proyecto
{
    internal class Programa //"Programa" es el nombre del archivo .cs
    {
       
        static void HolaMundo() //Usamos HolaMundo() sustituyendo  el static void Main.
        {
            Console.WriteLine("Hola Mundo");
        }
    }
}

 ```
 ### Maquina Parlante
 Primero crearemos un nuevo archivo .cs llamado
 > Maquina Parlante.cs
 
 Aquí haremos nuestra maquina parlante de la siguiente manera
 ```
 using System;

namespace CSHARP //El "CSHARP" es el nombre del Proyecto
{
    internal class MaquinaParlante //"MaquinaParlante" es el nombre del archivo .cs
    {
        public void Mensaje() //Este es el nombre del metodo
        {
            Console.WriteLine("Hola <<Tu nombre>>, mucho gusto yo soy la consola de c#");
            Console.WriteLine("Esta conversación la hago para mostar la capacidad de una maquina en hablar a través de mensajes :)");
            Console.WriteLine("Es un Placer Conocerte :) que tengas un muy buen dia");
        }
    }
}
 ```

 ¿Pero, como MaquinaParlante no tiene un static void Main(strings[] args) como lo podremos llamar?
 Aqui es donde entran los llamados a los métodos. como mencione anteriormente no explicare a detalle en este punto que son los llamados a metodos, es algo mas complicado que veremos adelante.
 
 Nos iremos al siguiente archivo:
 > Principal.cs

 En este escribiremos el siguiente código:
 ```
 using System;

namespace CSHARP //El "CSHARP" es el nombre del Proyecto
{
    internal class Principal
    {
        static void Main(String[] args)
        {
            MaquinaParlante mensaje = new MaquinaParlante(); //Llamar a maquina Parlante

            mensaje.Mensaje(); //Ejecutar el método mensaje de Maquina Parlante
        }
    }
}
 ```
 Con este código llamamos al archivo maquina parlante y ejecutamos su método Mensaje() que no permite mostrar el mensaje que escribimos en el programa.
 
 Con esto  nos debería dar el siguiente mensaje en la consola:
>Hola <<Tu nombre>>, mucho gusto yo soy la consola de c# <br></br>
>Esta conversación la hago para mostrar la capacidad de una maquina en hablar a través de mensajes :) <br></br>
>Es un Placer Conocerte :) que tengas un muy buen día
