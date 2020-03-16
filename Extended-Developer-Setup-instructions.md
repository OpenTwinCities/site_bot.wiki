## OS X
### pyenv
```bash
brew install pyenv
pyenv install
pyenv rehash
```
Then in your .bash_profile or .zshrc
```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
if command -v pyenv 1>/dev/null 2>&1; then
  eval "$(pyenv init -)"
fi
```
You'll need to source the file or open a new terminal for your changes to take effect

### pip
```bash
https://pip.pypa.io/en/stable/installing/#installing-with-get-pip-py
```

### site_bot
```bash
pip3 install virtualenv
pip3 install virtualenvwrapper
brew install pyenv-virtualenvwrapper
pyenv virtualenvwrapper
```
