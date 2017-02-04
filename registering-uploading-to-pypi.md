[make a file, ~/.pypirc](https://packaging.python.org/distributing/#create-an-account) 
then in this repo,
```bash
python setup.py sdist
python setup.py register -r https://pypi.python.org/pypi
twine upload dist/*
```