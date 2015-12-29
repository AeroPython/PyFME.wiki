(Copiado de https://github.com/AeroPython/aeropy/wiki/C%C3%B3mo-ejecutar-el-Test-Unitario-en-Windows)

Cómo ejecutar el [Test Unitario](https://github.com/AeroPython/ISA/wiki/Explicaci%C3%B3n-del-test-unitario) del modelo ISA:

El primer paso es tener el archivo test_isa.py y el archivo isa.py que contiene a la función atm(h) [más los archivos adicionales que ésta requiera] en una misma carpeta.

Opción 1:

Manteniendo la tecla Shift pulsada, hacemos click derecho en la carpeta y seleccionamos "Abrir ventana de comandos aquí".

![](http://i.imgur.com/x3JNa6o.png)

En la ventana de comandos, escribiremos "py.test" y ejecutamos con intro:

![](http://i.imgur.com/os3U1rE.png)

También podemos escribir "py.test --resultlog=test_isa_results.txt" para que nos guarde todo en un archivo de texto que podamos consultar.

![](http://i.imgur.com/bjCBj1J.png)

En cualquier caso, en la ventana de comandos se nos mostrarán los fallos o las pruebas que no pase nuestro modelo, y por último, el mensaje X Failed, Y passed in Z seconds a modo de resumen.