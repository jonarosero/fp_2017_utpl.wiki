# Instalacion de java y python en Windows
## Java
> Java es un lenguaje de programación de propósito general, concurrente, orientado a objetos que fue diseñado específicamente para tener tan pocas dependencias de implementación como fuera posible. 
> NetBeans es un entorno de desarrollo integrado libre, hecho principalmente para el lenguaje de programación Java. Existe además un número importante de módulos para extenderlo.
* Primero descargamos el paquete JDK, que es un conjunto de herramientas y librerias que nos permitiran compilar y ejecutar nuestros programas en el lenguaje java. Desde la pagina oficial: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Descargamos el IDE Netbeans desde su pagina oficial: . Donde podremos escoger para que lenguajes queremos trabajar.
* Una vez descargado, abrimos el archivo del JDK como administrador, seguimos todos los pasos del instalador y esperamos a que todos los paquetes se instalen.
* Cuando el JDK termine de instalar, abriremos el instalador de Netbeans como administrador y empezara a instalarse, aceptamos el contrato de licencia, escogemos los lenguajes en los que trabajara Netbeans, designamos el lugar de instalación y esperamos a que termine de instalar. 
* Ya instalado ambos componentes, procedemos a abrir el Netbeans y crear un nuevo proyecto para comprobar que no ha existido error alguno en el momento de la instalación. Caso contrario se procederá a desinstalar y volver los pasos anteriores.
## Python 
> Python es un lenguaje de programación interpretado cuya filosofía hace hincapié en una sintaxis que favorezca un código legible. Sublime Text es un editor de texto y editor de código fuente está escrito en C++ y Python para los plugins.
* Para poder trabajar con el lenguaje python en nuestros equipos con sistemas operativos windows, vamos a utilizar la IDE Sublime Text.
* El primer paso es descargar Sublime Text desde la pagina oficial: https://www.sublimetext.com/.
* Al finalizar la descarga procedemos a abrir el archivo descargado, escogeremos el lugar donde se ubicara el IDE y esperamos a que finalice la instalación.
* Abriremos el Sublime Text y probaremos que funcione correctamente. Caso contrario se procederá a desisntalar y volver a instalar.
# Instalacion de java y python en Linux
## Java
* Lo primero que haremos sera instalar el JDK abriendo una terminal, manteniendo presionado _crtl+alt+t_, y escribimos el siguiente comando _sudo apt-get install openjdk-8-jdk__ (8 es la version del JDK a instalar), se da un enter y se escribe la contraseña de administrador. Y esperamos hasta que descargue e instale el JDK.
* Ahora instalaremos el IDE Netbeans, buscaremos entre las pestañas el sistema operativo que usamos y descargamos el archivo. https://netbeans.org/downloads/
* Para instalar el archivo de instalación de Netbeans (extension .sh) tendremos que abrir la terminal, una vez abierto escribiremos el siguiente código _sh (nombre del archivo descargado).sh_. Ahora se abrirá la ventana de instalación del programa (se procede de la misma forma que en windows), solo toca esperar a que termine de instalar. 
* Ya instalado el Netbeans comprobamos que funciona sin errores. 
## Python 
* Primero abriremos una terminal manteniendo presionado _crtl+alt+t_, y añadiremos una ppa (archivos de paquetes personales) con la siguiente linea de comando _sudo add-apt-repository ppa:webupd8team/sublime-text-3_, ingresamos nuestra contraseña de administrador, esperamos a que se instalen los repositorios y añadimos la siguiente linea: _sudo apt-get update_, para actualizar los repositorios.
* Cuando termine de actualizar solo quedara añadir la ultima linea de comando que es: _sudo apt-get install sublime-text-installer_, esto instalara el Sublime Text directo en nuestro equipo.
* Solo queda probar que todo funcione debidamente y con eso concluye los métodos de instalación de java y python en Linux y Windows.
