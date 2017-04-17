# La clase _Scanner_
> Desde la versión 5.0 de Java, se ha incluido la case _Scanner_ la cual nos permite leer datos obtenidos de un teclado, fichero o un texto y guardándolos como una cadena de caracteres. Esta clase se incluyo para facilitar la entrada de datos, ya que se conecta directamente con _System.in._
* Para poder hacer uso de la clase Scanner se debe incluir el siguiente código en en e programa:

_import java.util.Scanner;_
* Para leer la entrada a la consola se debe construir un objeto de _Scanner_  pasando el objeto _System.in_ al constructor _Scanner_.
* Una vez creado el objeto _Scanner_, se pueden utilizar diferentes metodos para leer la entrada: _nexINT_ o _nextDouble_ para que lea enteros o flotantes.
* Después de llamar a los métodos, el programa esperara a que el usuario ingrese el valor y oprima Enter.

Un ejemplo de como hacer una entrada de datos usando la clase _Scanner_:

**package** _ejemploScanner;_

**import** _java.util.Scanner;_

**public class** _HolaMundoNombre_

{

     public static void main (String[] args)
     
     {
            
             Scanner scanner = nes Scanner (System.in);

             System.out.print ("Ingrese nombre edad altura: ");

             String nom = scanner.next();

             int edad = scanner.nestInt();

             double altura = scanner.nextDouble();

             System.out.println ("Nombre: "+nom + "Edad: " +edad + "Altura: " +altura);

       }

}

> Aunque la clase Scanner cuente con métodos para leer datos numéricos, es mas seguro y claro leer datos en forma de string y después convertirlos al tipo que se necesite.

## Bibliografía.
* Aguilar L., Martinez I. (2011). _PROGRAMACIÓN EN JAVA 6. Algoritmos, programación orientada a objetos e interfaz gráfica de usuarios. Primera edición._ México, D.F., México. McGRAW-HILL/INTERAMERICANA EDITORES, S.A. DE C.V.
* Moldes T. (2014). _Java 8._ Madrid, España. EDICIONES ANAYA MULTIMEDIA.  
* Parsian M. (2015). _Java Cookbook. Solutions and examples for java developers._ USA. O´Reilly Media, Inc.
* Sznajdleder P. (2013). _Java a fondo: estudio del lenguaje y desarrollo de aplicaciones. -2da ed.-_ Buenos Aires, Argentina. Alfaomega Grupo Editor Argentino.







 