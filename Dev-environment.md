# Development Setup

For easy contribution here you find the recommended setup:

1.  Update or install Homebrew
    Check and update your home-brew:
    ```bash
    brew doctor
    brew update
    ```    
    If you have no home-brew you can easily install it:
    ```bash
    xcode-select --install
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    echo >> /Users/sallius/.zprofile
    echo 'eval "$(/usr/local/bin/brew shellenv)"' >> /Users/sallius/.zprofile
    eval "$(/usr/local/bin/brew shellenv)"
    ```
2.  Install 'vscode' from [code.visualstudio.com](https://code.visualstudio.com/download)
    ```bash
    brew install --cask visual-studio-code
    ```
3.  Install 'docker-desktop' from [www.docker.com](https://www.docker.com/products/docker-desktop/)
    ```bash
    brew install --cask docker
    ```
4.  Install deadline and xz
    ```bash
    brew install readline xz
    ```
5.  Install `pyenv` so we can easily switch the Python version

    A description how to install `pyenv` you will find here: [pyenv project](https://github.com/pyenv/pyenv?tab=readme-ov-file#installation)  
    
    On MacOs you should use `home-brew`. Before you install new things, please check your installation and update `home-brew`.
    
    Then install `pyenv` and set some environments for your shell
    ```bash
    brew install pyenv

    echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zprofile
    echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zprofile
    echo 'eval "$(pyenv init -)"' >> ~/.zprofile
    ```
6.  Download repositories

    ```bash
    mkdir tsun
    cd tsun
    git clone https://github.com/s-allius/tsun-gen3-proxy.git
    git clone https://github.com/s-allius/tsun-gen3-proxy.wiki.git
    git clone https://github.com/s-allius/ha-addons.git
    
    ```

7.  Setup a virtual environment with `pyenv` and `venv`
 
    Start `vscode` and enter the workspace of the proxy:
    ```bash
    cd tsun-gen3-proxy
    code tsun.code-workspace
    ```
    Then open a new terminal (`zsh`) for the working-directory `tsun-gen3-proxy` and create the python environment:
    ```bash
    pyenv install 3.12.7
    pyenv local 3.12.7
    pyenv exec python3 -m venv .venv
    source .venv/bin/activate
    ```
8.  Install 'python' packages:

    ```bash
    python3 -m pip install --upgrade pip
    python3 -m pip install -r requirements.txt
    python3 -m pip install -r requirements-test.txt
    ```

9. Install `vscode` packages: `Python`, `Pylance`, `Docker`, `Flake8`, `yUML`, `Markdown All In One`, `markdownlint`, `Coverage Gutters`, `GitHub Pull Requests`

10. Optional: install hadolint for Dockerfile checking

    ```bash
    brew install hadolint
    ```
   and install the `vscode`package: `hadolint`

11. Create .env file and build your first docker container or Home Assistant Add-on
    
    Save the `.env-example` file as `.env` to create a new file. Now set the variable in the file with your values.
    Build a docker container:
    ```
    make dev
    ```
    or build a Home Assistant Add-on:
    ```bash
    make addon-dev
    ``` 
