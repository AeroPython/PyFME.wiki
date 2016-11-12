Para empezar a colaborar, te dejamos aquí una serie de pasos para descargar el software necesario y orientarte un poco en  tus primeros pasos con PyFME. 

# Paso 1. Descarga e instalación del software Anaconda.
Siguiendo los pasos que verás en su pagina web ( https://www.continuum.io/downloads) te descargarás tanto Python como una serie de paquetes (Numpy, matplotlib, etc) que te serán necesarios para ejecutar el programa.

# Paso 2. Descarga e instalación del software Git

## Paso 2.1. Descarga e instalación de Git

Yendo directamente a la página de descargas de Git: [Descarga de Git](https://git-scm.com/downloads) elegiremos la descarga de Git dependiendo del sistema operativo de nuestro ordenador.

## Paso 2.1. Crear cuenta en Git

Una vez instalado, abrimos el programa Git Bash que deberia estar encontrarse donde se bajo Git (para usuarios de Windows debería estar en el menu inicio tambien)

# Paso 3
Dentro del paquete Anaconda tienes herramientas que te pueden servir como entorno de desarrollo (IDE) para este proyecto (Spyder, notebooks de Jupyter,etc). Sin embargo, recomendamos el uso del programa Pycharm que también tiene apoyo logístico de Continuum como verás en los siguientes pasos para instalarlo: 

## Paso 3.1
Descarga la versión Community de PyCharm y sigue los pasos para su instalación. 

https://www.jetbrains.com/pycharm/download/#section=windows 

# Paso 4. Descarga del repositorio

En este paso tenemos varias formas de hacerlo:

## Paso 4.1.a. A través de PyCharm

Si te has decidido por bajarte PyCharm puedes descargarte el repositorio directamente a través de su interfaz gráfica.

### Paso 4.1.a.1
Creamos una copia en remoto del repositorio (que estará alojado en www.github.com) pulsando en la pestaña fork en la [página principal del repositorio de PyFME](https://github.com/AeroPython/PyFME)

### Paso 4.1.a.2
Entramos en PyCharm. Al entrar nos aparece un menu con distintas opciones. Pulsamos en "Check Out from Version Control". Nos aparecen una lista con los distintos softwares de control de versiones que soporta PyCharm. Elegimos Git.
Una vez hecho esto, tendremos que indicarle en la pestaña "Git Repository URL" la ubicación de nuestra copia remota.
Ejemplo: Si el nombre de nuestro usuario en Github es Raul y hemos hecho el fork (Paso 4.1.a.1) en nuestra carpeta principal en GitHub (para este ejemplo: https://github.com/Raul) la ubicación de nuestra copia remota será https://github.com/Raul/PyFME.
Hecho esto pulsamos la pestaña Clone.

## Paso 4.1.b. A través de interfaz gráfica que proporciona GitHub

Explicado en [Fork del repositorio y clone del repositorio](https://github.com/AeroPython/PyFME/wiki/Tutorial-paso-a-paso-del-flujo-de-trabajo). Siguiendo estos pasos crearas una copia del repositorio de PyFME en tu cuenta de GitHub y tambien crearás una copia local en tu propio ordenador.
