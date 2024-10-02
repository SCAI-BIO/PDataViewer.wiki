# Requirements

- Python >= 3.10
- Angular = 18.2.x
- Node.js >= 18.9.1
- TypeScript >= 5.4.0 <5.6.0

## How to Install the Requirements

1. [Windows](#how-to-install-the-requirements-on-windows)
2. [Linux](#how-to-install-the-requirements-on-linux)

### How to Install the Requirements on Windows

#### Python

1. **Download the Python Installer:**
   - Visit the [official Python website](https://www.python.org/downloads/).
   - Ensure you are downloading Python version 3.10 or higher, preferably 3.12.
   - Download the `.exe` installer for your system.

2. **Run the Installer:**
   - Open the downloaded Python installer.
   - **Check the box** that says "Add Python to PATH" at the bottom of the installer window.
   - Click **"Customize Installation"** if you want to select additional features like pip or IDLE, or simply click **"Install Now"** for the default options.

3. **Verify Installation:**
   - Open **Command Prompt** or **PowerShell**.
   - Type the following command and press Enter to verify Python installation:

     ```sh
     python --version
     ```

     This should return the installed version, confirming a successful installation.

4. **Verify PIP:**
   - To check if pip (Python's package manager) is installed, run:

     ```sh
     pip --version
     ```

   - If pip isn't installed, you can run the following command to install it manually:

     ```sh
     python -m ensurepip --upgrade
     ```

#### Node.js

1. **Download Node.js Installer:**
   - Visit the [official Node.js website](https://nodejs.org/).
   - Ensure you download a version **>= 18.9.1**.
   - Choose either the **LTS** (Long-Term Support) or **Current** version. The LTS version is typically recommended for stability.

2. **Run the Installer:**
   - Open the downloaded Node.js installer (`node-vx.x.x-x64.msi`).
   - Follow the prompts to complete the installation. The default installation options should suffice for most users.
   - Make sure **"Add to PATH"** is selected during the installation process so you can access Node.js from the command line.

3. **Verify Installation:**
   - Once the installation is complete, open **Command Prompt** or **PowerShell**.
   - Type the following commands to verify that Node.js and npm (Node Package Manager) are installed correctly:

     ```sh
     node --version
     ```

     This should return the installed version of Node.js.

     ```sh
     npm --version
     ```

     This should return the installed version of npm.

4. **Update npm:**
   - Ensure that npm is up-to-date, run the following command:

     ```sh
     npm install -g npm
     ```

#### TypeScript

1. **Install TypeScript via npm:**
   - After installing Node.js, TypeScript can be installed globally via npm. Open **Command Prompt** or **PowerShell**, and run the following command:
   > Replace x with the version of TypeScript, preferably version 5.5.4.

     ```sh
     npm install -g typescript5.x.x
     ```

2. **Verify TypeScript Installation:**
   - Once the installation is complete, verify that TypeScript is installed by running:

     ```sh
     tsc --version
     ```

     This should return the installed version of TypeScript. Ensure the version is **>= 5.4.0** and **< 5.6.0**.

#### Angular

1. **Install Angular CLI via npm:**
   - To install Angular, you will need the Angular CLI (Command Line Interface). Open **Command Prompt** or **PowerShell** and run the following command to install Angular globally:

     ```sh
     npm install -g @angular/cli
     ```

2. **Verify Angular Installation:**
   - After installation, verify that Angular CLI is installed by running:

     ```sh
     ng --version
     ```

     This should return the version of Angular CLI. Ensure it matches the version requirement (**18.2.x**).

### How to Install the Requirements on Linux

#### Python

1. **Update the package list:**
   - Open a terminal and run the following command to update your package manager:

     ```sh
     sudo apt update
     ```

2. **Install prerequisites:**
   - Install the required dependencies for building Python:

     ```sh
     sudo apt install -y build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git
     ```

3. **Install Python using [`pyenv`](https://github.com/pyenv/pyenv) (recommended):**
   - Install `pyenv` for managing multiple Python versions easily:

     ```sh
     curl https://pyenv.run | bash
     ```

   - Add the following lines to your `.bashrc` or `.zshrc` file to enable `pyenv`:

     ```sh
     export PATH="$HOME/.pyenv/bin:$PATH"
     eval "$(pyenv init --path)"
     eval "$(pyenv init -)"
     eval "$(pyenv virtualenv-init -)"
     ```

   - Restart your shell and install Python:

     ```sh
     pyenv install 3.12.x
     pyenv global 3.12.x
     ```

4. **Verify Python Installation:**
   - Check the Python version:

     ```sh
     python --version
     ```

5. **Verify PIP:**
   - To check if pip is installed, run:

     ```sh
     pip --version
     ```

#### Node.js

1. **Download and install Node.js**
   - To install Node.js from the official repository, run:

     ```sh
     curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
     ```

   - Restart the terminal.

     ```sh
     nvm install 20
     ```

2. **Verify Installation:**
   - Check the Node.js version:
     ```sh
     node --version
     ```
   - Check the npm version:
     ```sh
     npm --version
     ```

#### TypeScript

1. **Install TypeScript via npm:**
   - After Node.js is installed, run the following command:
     ```sh
     npm install typescript
     ```

2. **Verify TypeScript Installation:**
   - Run the following to check the TypeScript version:
     ```sh
     tsc --version
     ```

#### Angular

1. **Install Angular CLI via npm:**
   - Install the Angular CLI globally:
     ```sh
     npm install @angular/cli
     ```

2. **Verify Angular Installation:**
   - Run the following to verify the installation:
     ```sh
     ng --version
     ```