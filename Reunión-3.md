## Orden del día

2016-03-23

Revisión del estado del proyecto tras dos meses de muy baja actividad.

* Revisión de pull requests abiertos y determinar tareas para su integración.
* Revisión de issues abiertos y distribución de las tareas prioritarias.
* Fijar objetivos y fecha para nuevo milestone.

## Notas

### Pull requests

* [PR 56](https://github.com/AeroPython/PyFME/pull/56) (Óscar): Faltan tests (Óscar. Juanlu y Álex completarán estos tests) y añadir alguna señal de entrada en caso de que sea necesaria. 
* [PR 51](https://github.com/AeroPython/PyFME/pull/51) (Álex): Se decide incluirlo en el master. Juanjo se encargará de mejorar las condiciones iniciales y proponer mejoras al algoritmo.

### Issues

* [#57](https://github.com/AeroPython/PyFME/issues/57) y [#58](https://github.com/AeroPython/PyFME/issues/58): Quedan a cargo de Óscar. Tomando como ejemplo uno de los casos de ejemplo actuales, se implementarán en un módulo a parte las funciones más habituales para la definición de los casos. 

* [#52](https://github.com/AeroPython/PyFME/issues/52): Se plantea la implementación de un nuevo avión desde cero con un modelo aerodinámico más completo que incluya más condiciones de vuelo, efectos no estacionarios más importantes... La tarea comenzará por una revisión de los modelos disponibles en la bibliografía y otros simuladores conocidos. Se encargarán del trabajo Dani y Álex.

* [#49](https://github.com/AeroPython/PyFME/issues/49): Se adopta el docstring de la wiki https://github.com/AeroPython/PyFME/wiki/Documentation-&-docstrings.

* Los casos de ejemplo y tests así como as validaciones quedan pendientes de los scripts de lanzamiento de casos (#57 y #58) así como de la implementación del nuevo avión. No obstante, Óscar irá haciendo pruebas a medida que avance.

* [#10](https://github.com/AeroPython/PyFME/issues/10): Juanlu planteará alguna opción nueva a lo largo de las próximas semanas.

* Se reportan problemas en la pruebas hechas al pasar el avión por psi=0, Juanjo abrirá el nuevo issue y queda encargado de investigarlo.

* Se acuerda añadir una explicación en la wiki sobre como añadir al repositorio personal la rama de otra persona. Esto es útil para probar cosas que están en los pull requests o contribuir a ellos. Encargado Álex.

### Próximo Milestone.

Se fija un la fecha del milestone pendiente para el día 01/05/2016. 
