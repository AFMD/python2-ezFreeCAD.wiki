[make a file, ~/.pypirc](https://packaging.python.org/distributing/#create-an-account) 
then in this repo,
```bash
python setup.py sdist
twine upload dist/*
```