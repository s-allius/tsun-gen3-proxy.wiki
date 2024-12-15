# Development Setup

For easy contribution here you find the recommended setup:

1.  Install Homebrew
1.  Install 'vscode' from [code.visualstudio.com](https://code.visualstudio.com/download)
2.  Install 'docker-desktop' from [www.docker.com](https://www.docker.com/products/docker-desktop/)
3.  Install `pyenv` so we can easily switch the Python version

    A description how to install `pyenv` you will find here: [pyenv project](https://github.com/pyenv/pyenv?tab=readme-ov-file#installation)  
    
    On MacOs you should use `home-brew`. Before you install new things, please check your installation and update `home-brew`.
    ```bash
    brew doctor
    brew update
    ```
    Then install `pyenv` and set some environments for your shell
    ```bash
    brew install pyenv

    echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zprofile
    echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zprofile
    echo 'eval "$(pyenv init -)"' >> ~/.zprofile
    ```

3.  Setup a virtual environment with `pyenv` and `venv`
 
    Start `vscode` and enter the workspace of the proxy. Then open a new terminal (`zsh`) and create the python environment:
    ```bash
    pyenv install 3.12.7
    pyenv local 3.12.7
    pyenv exec python3 -m venv .venv
    source .venv/bin/activate
    ```
4.  Install 'python' packages:

    ```bash
    python3 -m pip install --upgrade pip
    python3 -m pip install -r requirements.txt
    python3 -m pip install -r requirements-test.txt
    ```

5. Install `vscode` packages: `Python`, `Pylance`, `Docker`, `Flake8`, `yUML`, `Markdown All In One`, `markdownlint`, `Coverage Gutters`

6. Optional: install hadolint for Dockerfile checking

   ```bash
   brew install hadolint
   ```
   and install the `vscode`package: `hadolint`
