**Step 1**
```
$ git checkout master
$ git pull origin master

$ make cleandocs docs

$ pytest --cov-report html --cov=histolab tests 
```

**Step 2**
 - Update __version__ in `src/histolab/__init__.py`
 - Summarize changes for new version in CHANGELOG.md.

**Step 3**
```
$ make dist
```
Prepare and tag a release commit (substitute actual new release number). The important step of adding a tag allows us to reconstruct a particular release once all the branches have disappeared or moved on:
```
$ git commit -m 'release: prepare vX.X.X release'
$ git tag -a vX.X.X -m 'Release version X.X.X'
```

**Step 4**
```
$ git push
$ git push --tags
```

**Step 5**
```
$ make build
$ make upload
```

BEFORE UPLOAD TO THE OFFICIAL PYPI TRY FIRST ON THE PYPI TEST
https://packaging.python.org/guides/using-testpypi/#using-testpypi-with-twine