# Requirements

- Python >= 3.10
- Angular = 18.2.x
- Node.js >= 18.9.1
- TypeScript >= 5.4.0, <5.6.0

## Contents
- [Requirements](#requirements)
- [How to Install the Requirements](#how-to-install-the-requirements)
  - [Windows](#how-to-install-the-requirements-on-windows)
    - [Python](#python)
    - [Node.js](#nodejs)
    - [TypeScript](#typescript)
    - [Angular](#angular)
  - [Linux](#how-to-install-the-requirements-on-linux)
    - [Python](#python-1)
    - [Node.js](#nodejs-1)
    - [TypeScript](#typescript-1)
    - [Angular](#angular-1)

---

## How to Install the Requirements

1. [Windows](#how-to-install-the-requirements-on-windows)
2. [Linux](#how-to-install-the-requirements-on-linux)

### How to Install the Requirements on Windows

#### Python

1. **Download the Python Installer:**
   - Visit the [official Python website](https://www.python.org/downloads/).
   - Ensure you are downloading Python version 3.10 or higher (preferably 3.12).
   - Download the `.exe` installer for your system.

2. **Run the Installer:**
   - Open the downloaded Python installer.
   - **Check the box** that says "Add Python to PATH" at the bottom of the installer window.
   - Click **"Customize Installation"** if you want to select additional features like pip or IDLE, or simply click **"Install Now"** for the default options.

3. **Verify Installation:**
   - Open **Command Prompt** or **PowerShell**.
   - Run:

     ```sh
     python --version
     ```
   - Ensure it returns Python version 3.10 or higher.

4. **Verify pip installation:**
   - Run:

     ```sh
     pip --version
     ```

   - If pip is not installed, install it manually:

     ```sh
     python -m ensurepip --upgrade
     ```

#### Node.js

1. **Download Node.js Installer:**
   - Visit the [official Node.js website](https://nodejs.org/).
   - Ensure you download a version **>= 18.9.1** (LTS preferred).

2. **Run the Installer:**
   - Open the `.msi` installer and follow the prompts.
   - Ensure **"Add to PATH"** is selected.

3. **Verify Installation:**
   - Run the following to check versions:

     ```sh
     node --version
     npm --version
     ```

4. **Update npm (if necessary):**
   - Run

     ```sh
     npm install -g npm
     ```

#### TypeScript

1. **Install TypeScript globally via npm:**
   - Run

     ```sh
     npm install -g typescript5.x.x
     ```

   - Replace `x.x`with the version (e.g., 5.5.4).

2. **Verify Installation:**
   - Run:

     ```sh
     tsc --version
     ```
   - Ensure the version is >= 5.4.0 and < 5.6.0

#### Angular

1. **Install Angular CLI:**
   - Run:

     ```sh
     npm install -g @angular/cli@18.2.x
     ```

2. **Verify Angular Installation:**
   - Run:

     ```sh
     ng --version
     ```

### How to Install the Requirements on Linux

#### Python

1. **Update the package list:**
   - Run:

     ```sh
     sudo apt update
     ```

2. **Install dependencies for building Python:**

     ```sh
     sudo apt install -y build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git
     ```

3. **Install Python using [`pyenv`](https://github.com/pyenv/pyenv):**
   - Run:

     ```sh
     curl https://pyenv.run | bash
     ```

   - Add the following lines to your `.bashrc` or `.zshrc`:

     ```sh
     export PATH="$HOME/.pyenv/bin:$PATH"
     eval "$(pyenv init --path)"
     eval "$(pyenv init -)"
     eval "$(pyenv virtualenv-init -)"
     ```

   - Restart the terminal and install Python:

     ```sh
     pyenv install 3.12.x
     pyenv global 3.12.x
     ```

4. **Verify Installation:**

     ```sh
     python --version
     pip --version
     ```

#### Node.js

1. **Install Node.js using nvm**
   - Run:

     ```sh
     curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
     ```

   - Restart the terminal, then run:

     ```sh
     nvm install 20
     ```

2. **Verify Installation:**

     ```sh
     node --version
     npm --version
     ```

#### TypeScript

1. **Install TypeScript:**
   - Run:
     ```sh
     npm install typescript@5.x.x
     ```

2. **Verify Installation:**
     ```sh
     tsc --version
     ```

#### Angular

1. **Install Angular CLI:**
   - Run:
     ```sh
     npm install @angular/cli@18.2.x
     ```

2. **Verify Angular Installation:**
     ```sh
     ng --version
     ```