 ### Sintaxis
 C# como todo lenguaje de programación tiene sus reglas de sintaxis, este permite mantener un orden al momento de codificar y hacer programas.
 
 El siguiente código es un ejemplo de como funciona la sintaxis de c#

 ```
 using System; //Para utilizar las clases relacionadas al sistema, de ahí su nombre system


//Las lineas vacias las ignora c#, pero es una buena práctica dejar una división para mejor legibilidad

// se utilizan las // para hacer un comentario
// Se utiliza /**/ para hacer un bloque de comentario

namespace CSHARP //namespace es utilizado para organizar el código, es el contenedor para otras clases y otros namespaces
{ // Las {} son indicador de donde empieza y termina un bloque de código
    public class Syntaxis // la palabra reservada class es un contenedor de datos  métodos, esta permite la funcionalidad de tu programa
    {
        public void sintaxis() //Este es un método, permite la funcionalidad del código
        {

            /*static void Main(string[] args) // Main es donde se ejecuta cualquier código que este dentro de este bloque
            {

            } */

            Console.WriteLine("Explicando la sintaxis de c#"); // Console es una clase de System,  
            Console.WriteLine("Explicando el ;"); //Toda línea de código o sentencia siempre debe terminar con ;


        }
    }


}
 ```

  ***Using System;*** se coloca para para utilizar las clases relacionadas al sistema

  Las ***líneas vacías*** en c# son ignoradas, pero sirven para dar orden y legibilidad al código
  
  Los ***//*** Se utilizan para comentar código, como es el caso del código antes mencionado.
  >// Este es un comentario en c#

  

  El /* de inicio y el */ de salida nos sirven para realizar comentarios de bloque como el siguiente ejemplo:
  ```
  /*
  Esto seria solo un comentario en c#
  aunque yo coloque:
  Console.WriteLine("Hola Mundo");
  No se va a ejecutar, debido a que es un comentario
  */
  ```
  #### Los comentarios 
  Los comentarios en C# sirven para dar un norte de que hace el código, también puede servir como referencia cuando se vuelva a visitar el código saber con mayor facilidad de que se trata

  El ***namespace*** se utiliza para organizar el código, es el contenedor de clases y otros namespace

  Las <strong>"{ " "}"</strong> son utilizadas para indicar donde empieza y termina un bloque de código
  ```
  { // aquí empieza el bloque código

  /* Código */


  } //aqui termina el bloque de código
  ```
  La palabra reservada ***class*** se utiliza como un contenedor de datos, métodos, esto permite la funcionalidad del código
  ```
  public class Syntaxis
  {
  //método a
  //método b
  .
  .
  .
  //método z

  }

  ```


  La palabra reservada ***public*** es para indicar que cualquier clase o código pueda hacer uso de este método
  La palabra reservada ***void*** es un método, y es algo que no retona nada,su traducción en español es ***"vacio"***
  ```
  public void sintaxis ()
  {
        /*Código*/
  }
  ```

  El ***static void Main(string[] args)*** **{**  **}** es la función principal en cualquier proyecto de c#, este se ejecuta siempre.
  
  Un ejemplo del uso de métodos de ***System*** es la palabra reservada ***Console*** que permite generar salidas como por ejemplo
  > Console.WriteLine("Hola Mundo");

  sino se usara system se tendría que escribir de la siguiente manera

  > System.Console.WriteLine("Hola Mundo);

 ### El famoso :
 # ;
 El punto y coma ";" es la pesadilla de nuevo y antiguos programadores, en el caso de c# toda sentencias/línea de código debe terminar con un punto y coma

Ahora para llamar a Sintaxis usamos el siguiente llamado en principal:

 ```
 using System;

namespace CSHARP
{
    internal class Principal
    {
        static void Main(String[] args)
        {
            /*
             Llamar a Syntax
             */
            Syntaxis syntax = new Syntaxis();
            syntax.sintaxis();



        }
    }
}
 ```
 ### En esta ocasión no hay código extra