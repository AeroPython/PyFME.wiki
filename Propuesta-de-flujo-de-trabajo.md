Evitar `push` al repositorio principal, ya sea a la rama `master` o a otras ramas, y hacer `push` al fork particular.

Primero, **hacer fork** del [repositorio](https://github.com/AeroPython/PyFME) (arriba a la derecha).

Luego, en la terminal:
```
$ git clone https://github.com/USUARIO/PyFME.git
$ cd PyFME/
$ git remote add upstream https://github.com/AeroPython/PyFME.git
$ # Si el anterior da problemas:
$ git remote remove upstream
$ git remote add upstream https://github.com/AeroPython/PyFME.git  # URL alternativa
```

Para añadir cambios:

```
$ git checkout -b mis-cambios  # Crea nueva rama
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

Cuando la pull request se alarga en el tiempo y hay cambios en master (por ejemplo, si se integra código relacionado) conviene actualizar nuestra rama de trabajo. Lo haremos con un `git merge`†:

```bash
# Volvemos momentáneamente a master para actualizar
$ git checkout master  # Vamos a la rama master
$ git fetch upstream  # Se trae los cambios del repositorio original
$ git merge --ff-only upstream/master  # Nos ponemos al día
$ git push origin master  # Actualizamos nuestro fork
$ git checkout mis-cambios  # Volvemos a la rama de trabajo
$ git merge master  # Salta un mensaje para hacer un commit
```

† Para más información sobre el tema: https://www.atlassian.com/git/articles/git-team-workflows-merge-or-rebase/
Y con dibujos: https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough

***

### Para ver un ejemplo más detallado: https://github.com/AeroPython/PyFME/wiki/Tutorial-paso-a-paso-del-flujo-de-trabajo.