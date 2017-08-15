- [ ] create branch release/version
- [ ] Update changelogs in /changes/version.rst
- [ ] Updatre index in in /changes/index.rst
- [ ] Bump python version in qcodes/version.py
- [ ] OPEN PR
- [ ] Squash into one commit: release/version
- [ ] Create release on github + pastse changelog into release description


- [ ] build locally: 

```
python setup.py sdist bdist_wheel
``` 

- [ ] upload to pypitest

```
twine upload -r pypitest dist/*
```


- [ ] check all is good in pypi
- [ ] double check that the doi points to the release page

- [ ] finally release to pypi


```
twine upload -r pypi dist/*
```
- [ ] Update zenodo doi link in readme to point to latest release