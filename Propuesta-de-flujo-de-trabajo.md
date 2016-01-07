Evitar `push` al repositorio principal, ya sea a la rama `master` o a otras ramas, y hacer `push` al fork particular.

Primero, **hacer fork** del [repositorio](https://github.com/AeroPython/PyFME) (arriba a la derecha).

Luego, en la terminal:
```
$ git clone git@github.com:USUARIO/PyFME.git
$ cd PyFME/
$ git remote add upstream git@github.com:AeroPython/PyFME.git
```

Para añadir cambios:

```
$ git checkout --branch mis-cambios  # Crea nueva rama
$ # Se hacen los cambios
$ git push origin mis-cambios  # Esto hace push al fork
```

Después de integrar la _pull request_:

```
$ git checkout master  # Vamos a la rama master
$ git fetch upstream  # Se trae los cambios del repositorio original
$ git merge --ff-only upstream/master  # Nos ponemos al día
$ git branch --delete mis-cambios  # No hace más falta la rama de cambios
$ git push origin --delete mis-cambios  # Eliminamos la rama remotamente, ver http://stackoverflow.com/a/2003515/554319
$ git push origin master  # Actualizamos nuestro fork
```

***

### Para ver un ejemplo más detallado: https://github.com/AeroPython/PyFME/wiki/Tutorial-paso-a-paso-del-flujo-de-trabajo.