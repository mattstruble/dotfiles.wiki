Getting Neovim to work with python requires some clever uses of pyenv and virtual environments. 

The [python.lua](https://github.com/mattstruble/dotfiles/blob/master/nvim/.config/nvim/lua/mestruble/lang/python.lua) will do try its best to autodetect the virtual environment using poetry, pipenv, pdm, or finding a local `.venv` file. 

Should auto-detect fail, then the below outlines a workflow using `pyenv-virtualenv`: 

```
pyenv install <PYTHON_VERSION>

pyenv virtualenv <PYTHON_VERSION> <PROJECT_NAME>

pyenv activate <PROJECT_NAME>

nvim
```

When combined with TMUX this will allow multiple different python environments to be used across different projects. By activating the pyenv prior to entering nvim we ensure that it is using the proper virtual environment. 