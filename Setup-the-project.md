<!-- TOC -->
* [Setup & configure environment](#setup--configure-environment)
  * [Download and install an Integrated Development Environment (IDE).](#download-and-install-an-integrated-development-environment-ide)
  * [Download and install Python.](#download-and-install-python)
  * [Download and install Poetry](#download-and-install-poetry)
* [Create the project with all needed test libraries.](#create-the-project-with-all-needed-test-libraries)
<!-- TOC -->

# Setup & configure environment

## Download and install an Integrated Development Environment (IDE).

Using PyCharm (Community Edition) as the IDE
- Windows: https://www.jetbrains.com/pycharm/download/?section=windows
- Unix: https://www.jetbrains.com/pycharm/download/?section=linux

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/d00f292f-2d00-471e-9f00-402530d457b8)

## Download and install Python.

For Windows: https://www.python.org/downloads/windows/

Download `Windows installer (64-bit)` with the latest version for a particular OS (recommend at least `3.11`)

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/ccc0b91c-c743-4c1e-bac8-6d9bdde4573a)

- Click **Install Now** and follow the instructions prompted by the Python setup modal. Python will usually be installed in **C:\Users\%USERNAME%\AppData\Local\Programs\Python\\<Python_version>**
- Remember to tick **“Add python.exe to PATH”**

In case the default PATH is too long, or you are an advanced user. Select the option **Customize installation**

In case you forgot to tick the `Add python.exe to PATH`, be sure to manually add this to your environment variable PATH by following these steps

```Bash
$Env:Path += ";C:\Users\$Env:USERNAME\AppData\Local\Programs\Python\<Python_version>"; setx -m PATH "$Env:Path"
```

For Windows:

Search for `Edit the system environment variables`

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/02d50469-077a-4b15-81ab-eee71a37cc4e)

Go to `Advanced` > `Environment Variables`

Under the section `System variables` > variable `Path`, add 2 new lines for Python. For example

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/baf3bf4c-0b2f-44a6-a0e2-b98a79172d12)

To verify the Python is installed successfully. You can open CMD and exec the command, it should return the correct version.

```bash
python --version
```

## Download and install Poetry

For Windows

```Bash
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

For Unix

```Bash
curl -sSL https://install.python-poetry.org | python3 -
```

Set the system `PATH` for Poetry is executable. Using `Windows PowerShell` with `Run as Administrator`

```Bash
$Env:Path += ";C:\Users\$Env:USERNAME\AppData\Roaming\Python\Scripts"; setx -m PATH "$Env:Path"
```

```Bash
poetry --version
```

References:
- https://www.freecodecamp.org/news/how-to-build-and-publish-python-packages-with-poetry/

# Create the project with all needed test libraries.

Create a new Poetry project by using the `new` command followed by the name of the project. For example

```Bash
poetry new test-automation-fwk-python
```

These 2 configs are used to create the virtual environment in the project and the project will use it.

```Bash
cd test-automation-fwk-python
poetry config --local virtualenvs.create true
poetry config --local virtualenvs.in-project true
```

For any `config --local` it will be added to `poetry.toml` which is the local configuration file for Poetry instances.

Initialize `.env` in the project

```Bash
poetry install
```

Open the project in IDE (PyCharm)

With the virtual env created in the project by Poetry, once open the project in IDE, the IDE can configure the base interpreter by using `.venv` itself

We have created the project with the isolated virtual environment, and successfully activated it. We are able to add more dependencies to the project via Poetry command `add`.

For example, from scratch the project is empty, run the `poetry add` command below one by one to install these essential libraries.

```bash
poetry add robotframework
poetry add robotframework-pythonlibcore
poetry add robotframework-ride
poetry add selenium
```

These libraries will be installed in the isolated `.venv` of our project only.

One good practice is to save the project dependencies in a `requirements.txt` file. With Poetry project, to create a `requirements.txt` file from the `poetry.lock` file, you can use the following command:

```bash
poetry export --without-hashes --format=requirements.txt --output=requirements.txt
```
If while working on the project, you decided to add more libraries, you can re-run the same command to save the newly added libraries.

If you decide to set up the same project on a different machine, or the project with existing, you can install all the same dependencies. Just a single command

```bash
poetry install
```

Create a `.gitignore` file to ignore `Virtualenv` resources and others to reduce the size of the project before pushing to SCM. For example `.gitignore` contains

```bash
.venv
.idea
poetry.lock
```

You are able to launch the [RIDE](https://github.com/robotframework/RIDE) (the IDE exclusive for [Robot Framework](https://robotframework.org/) tests) with the `Virtualenv` in the project. For example, open the project in Terminal

```bash
.\.venv\Scripts\activate
ride
```

Or double-click to launch `.venv\Scripts\ride.py`