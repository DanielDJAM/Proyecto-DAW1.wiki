##  Requisitos de **Exchange**
A continuación de se detallaran los requisitos recomendados para ejecutar la aplicación **Enchange**.
<br>
### Hardware
<br>

| Procesador:| AMD Athlon X4 940 3,2 GHz o Intel Core i3 3,4 GHz | 
| -- | -- | 
| RAM:| 4 GB| 
| Almacenamiento: | 6GB | 

<br>

### Software

<br>

| Nombre| Descripción | versión|
| -- | -- | --|
| Sistema Operativo| Windows, Mac o Linux | Windows 8 ≥ , MacOS(Capitan ≥), Linux 9 ≥|
| Java |JRE| 7 ≥|
| Java Update| ---- | Última versión|
| JDK| ---- | 1.8 ≥|
| Maven| con su variable de entorno bien configurada | 3.8.1 ≥|
| SGDB| SQLite | Última versión|
| Interprete de código Java| VSC, NetBeans| 8 ≥|

<br>

## Instalación


Para poder interactuar con nuestra aplicación, recomendamos el uso de **JAVA 8 o superiores**. Aqui ofrecemos un enlace a su página oficial donde podrás descargarlo con mayor facilidad.

También se requiere tener instalado **Maven** superiores a la versión **3.5.0**. A continuación, te proporcionaremos diferentes modos de instalarlo, ya sea mediante CLI (Comandos) o GUI(Entorno gráfico). Para poder lanzar y manipular nuestro código, se requiere Visual Studio Code (VSC) en cualquier versión, es indiferente.

Por último, necesitaremos un Java Development Kit (JDK) versiones superiores a la 8. Puedes descargarlo desde su página oficial más abajo.

<br>

### Windows


* Java Entorno gráfico (GUI): [Descargar Java(GUI).](https://www.java.com/es/download/ie_manual.jsp)

* Maven Entorno gráfico(GUI): [Descargar Maven(GUI).](https://dev.to/vanessa_corredor/instalar-manualmente-maven-en-windows-10-50pb)

* Maven comando: [Descargar Maven(CLI).](https://howtodoinjava.com/maven/how-to-install-maven-on-windows/)

* Java Development Kit (JDK) Entorno gráfico (GUI): [Descargar JDK(GUI).](https://docs.oracle.com/cd/E21764_01/doc.1111/e14142/guimode.htm#WLSIG231)

* Java Development Kit (JDK) Comandos (CLI): [Descargar JDK(CLI).](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-microsoft-windows-platforms.html#GUID-A7E27B90-A28D-4237-9383-A58B416071CA)

* Visual Studio Code (VSC) Entorno gráfico: [Descargar VSC (GUI).](https://www.mclibre.org/consultar/informatica/lecciones/vsc-instalacion.html)

<br>

### GNU/Linux

Ya que estamos en la parte de Linux, no vemos la necesidad de disponer de una descarga en Entorno gráfico, ya que pensamos que has tenido un recorrido previo si usas distros GNU/Linux y estás curtido en el campo de la informática. Por ello, facilitamos que lo puedas instalar mediante comandos (CLI).


* Java desde la página oficial: [Descargar Java comandos (CLI).](https://www.java.com/es/download/help/linux_x64_install.html)

* Maven desde la página oficial: [Descargar Maven comando(CLI).](https://maven.apache.org/install.html)

* JDK : [Descargar JDK comandos (CLI).](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-linux-platforms.html#GUID-737A84E4-2EFF-4D38-8E60-3E29D1B884B8)

* Visual Studio Code (VSC): [Descargar VSC (CLI).](https://ubunlog.com/visual-studio-code-editor-codigo-abierto-ubuntu-20-04/)

<br>

##  Manual de usuario

El siguiente manual le permitirá comprender las principales funcionalidades básicas de **Exchange**.

### Menu principal.

<br>

| Opciones | Descripción | 
| -- | -- | 
| 1. Log in. | Si ya eres un usuario registrado, puedes acceder a la aplicación mediante el email y la contraseña. |
| 2. Registrarse. | Si no eres miembro, puedes registrarte para poder acceder a nuestra aplicación. | 
| 3. Listar Top 10 criptomonedas. | Se listarán las top 10 criptomonedas sin que ser miembro sea necesario. |
| 4. Listar criptomonedas. | Se listarán tantas criptomonedas como desees. |
| 5. Salir. | Salir de la aplicación. |

<br>

<img src="https://github.com/DanielDJAM/Proyecto-DAW1/blob/main/img/menu.png"></img>

### Menu de registro.

<br>

| Opciones | Descripción | 
| -- | -- | 
| 1. Datos Personales. | Datos personales del usuario. |
| 2. Direccion. | Direccion del usuario. | 
| 3. Metodo de pago. | Datos de la tarjeta de crédito del usuario. |
| 4. Datos de Miembro. | Datos del miembro como el email y la contraseña. |
| 5. Ver el estado del registro. | Podrás ver la progresión sobre la creación del Miembro. |
| 6. Finalizar Registro. | Finalización del registro. |
| 7. Salir. | Salir de la aplicación. |

<br>

<img src="https://github.com/DanielDJAM/Proyecto-DAW1/blob/main/img/menu2.png"></img>

### Menu de Configuración.

<br>

| Opciones | Descripción | 
| -- | -- | 
| 1. Cambiar mis datos. | Podrás cambiar todos los datos que obtuvimos en el registro. |
| 2. Eliminar mi cuenta. | Procederá a la eliminación definitiva de la cuenta. | 
| 3. Salir. | Salir de la aplicación. |

<br>

<img src="https://github.com/DanielDJAM/Proyecto-DAW1/blob/main/img/menu3.png"></img>

### Menu de Mercado.

<br>

| Opciones | Descripción | 
| -- | -- | 
| 1. Comprar. | Si tienes saldo, podrás comprar cualquier cryptomoneda. |
| 2. Vender. | Si posees alguna cryptomoneda, podrás venderla. | 
| 3. Listar mis monedas. | Se listarán todas las monedas que tenga el miembro en su cartera, así como su cantidad. |
| 4. Listar Top 10 criptomonedas. | Se listarán las top 10 criptomonedas sin que ser miembro sea necesario. |
| 5. Listar criptomonedas. | Se listarán tantas criptomonedas como desees. |
| 6. Salir. | Salir de la aplicación. |

<br>

<img src="https://github.com/DanielDJAM/Proyecto-DAW1/blob/main/img/menu4.png"></img>