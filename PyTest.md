Steps to run PyTest:

1. Install requirements.txt dependencies: 
```
pip install -r "requirements.txt"
```

2. Run:
```
python -m pytest
```

The reason why you should use python -m pytest instead of just pytest is because of how the python path is set. By running python -m pytest the path includes the current working directory, but pytest does not and throws an error "No module named app". (since the current working directory isn't always added)