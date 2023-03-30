Getting Neovim to work with python requires the use of `pyenv-virtualenv`. 

An example workflow: 

```
pyenv install <PYTHON_VERSION>

pyenv virtualenv <PYTHON_VERSION> <PROJECT_NAME>

pyenv activate <PROJECT_NAME>

nvim
```

When combined with TMUX this will allow multiple different python environments to be used across different projects. By activating the pyenv prior to entering nvim we ensure that it is using the proper virtual environment. 