## Orden del día

2016-07-06

* Toma de contacto
* Explicación de la nueva arquitectura orientada a objetos
* Definición de objetivos futuros

## Notas

* Álex explicó la nueva arquitectura orientada a objetos [PR 65](https://github.com/AeroPython/PyFME/pull/65).

  - Se acordó dejar el modelo de ejecución como está e ir refinándolo en futuras iteraciones cuando se implementen nuevos modelos (avión, entorno, viento).
  - Falta que la PR 56 esté en verde para poder incluir el código, adaptando el código y las pruebas del resto del paquete e incluyendo algo de documentación.

* Se acordó cuál debía ser el trabajo a desarrollar de aquí al próximo hito

  - Jesús se encargará de hacer un diagrama de cajas que ilustre el flujo de datos en una simulación normal.
  - Álex escribirá algo de documentación para que se pueda tener una visión global del simulador, complementado con los diagramas.
  - Dani y Óscar se encargarán de programar la visualización de los resultados, haciendo que se almacene la historia de las variables necesarias en las clases si fuese necesario.
  - Juanlu se encargará de refinar la API del trimador para hacer más fácil la gestión de controles (https://github.com/AeroPython/PyFME/issues/62). Esto se puede hacer en un PR aparte para no bloquear la PR 56.
  - Quedará pendiente añadir pruebas de todo cuando el código esté más asentado.
  - Todo lo que se salga de esto se postpone para la versión v0.2.

## Próximo hito

**PyFME v0.1** debe estar listo para el cierre de la llamada a propuestas de la PyData Colonia que se celebrará en la sede del DLR. **La fecha límite se fija en 15 de septiembre** http://pydata.org/cologne2016/cfp/, y la conferencia tendrá lugar entre el 28 y el 30 de noviembre.