# Getting Started

This page will provide you with information on how to set up your development environment and start contributing to the project.

## Setting Up Your General Development Environment

To set up your development environment, you will need to install the following tools:

### Git

Git is a distributed version control system that allows you to track changes in your codebase and collaborate with other developers. You can download Git from the official website: [https://git-scm.com/](https://git-scm.com/).

### Node.js

Node.js is a JavaScript runtime that allows you to run JavaScript code outside of a web browser. You can download Node.js from the official website: [https://nodejs.org/](https://nodejs.org/). However, it is **recommended** to use a version manager like NVM to manage multiple versions of Node.js on your machine.

Windows user can use [NVM for Windows](https://github.com/coreybutler/nvm-windows/releases). Navigate to the releases page and download the latest version of the installer.

![NVM for Windows](images/nvm_download.png)

After downloading the installer, run it and follow the installation instructions. Once installed, open a new terminal window and run the following command to install the latest version of Node.js:

```bash
nvm install latest
```

Now you can use the following command to switch to the latest version of Node.js:

```bash
nvm use latest
```

This will install the latest version of Node.js on your machine. You can verify the installation by running the following command:

```bash
node -v
```


### Yarn

Yarn is a package manager for Node.js that allows you to manage dependencies in your project. 

After installing Node.js, you can install Yarn by running the following command:

```bash
npm install -g yarn
```

This will install Yarn globally on your machine. You can verify the installation by running the following command:

```bash
yarn -v
```

### Visual Studio Code

Visual Studio Code is a lightweight code editor that provides support for various programming languages and tools. You can download Visual Studio Code from the official website: [https://code.visualstudio.com/](https://code.visualstudio.com/).


## Setting Up Your Frontend Development Environment

No additional setup is required for frontend development. 

## Setting Up Your Backend Development Environment

To set up your backend development environment, you will need to install the following tools:

### WSL 2

WSL 2 is a compatibility layer for running Linux binary executables natively on Windows. 

To install WSL 2, follow the instructions below:

1. Open PowerShell as an administrator and run the following command to enable the Windows Subsystem for Linux feature:
```bash
wsl --install
```
2. Restart your computer when prompted.
3. Open the Microsoft Store and search for "Ubuntu". Click on the "Ubuntu" app and install it.
4. Open the Ubuntu app and follow the instructions to set up your Linux environment.
5. Once the setup is complete, you can run the following command to update the package list and install the required packages:
```bash
sudo apt update
```
### Docker Desktop

Docker Desktop is a tool that allows you to run Docker containers on your machine. You can download Docker Desktop from the official website: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop). Ensure that you have **WSL 2 installed** before installing Docker Desktop.

After installing Docker Desktop, you can run the following command to verify the installation:

```bash
docker --version
```

