1. Se crea una nueva rama a partir de master, por ejemplo `0.1.x`
2. Se cambia el string de la versión en:
  * README
  * setup.py
  * CI scripts
  * Sphinx `conf.py`
3. Check that the release branch will be tested on CI
4. Check all the badges in README point to the appropriate git branch
5. Crear tag, por ejemplo `git tag -a v0.1.0`
5. Test in https://testpypi.python.org/pypi first using `python setup.py register -r https://testpypi.python.org/pypi`

## Release

```
$ python setup.py sdist
$ python setup.py sdist upload
```
