# Download and Install an Integrated Development Environment (IDE).

Using PyCharm (Community Edition) as the IDE
- Windows: https://www.jetbrains.com/pycharm/download/?section=windows
- Unix: https://www.jetbrains.com/pycharm/download/?section=linux
![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/d00f292f-2d00-471e-9f00-402530d457b8)

# Download and Install Python.

For Windows: https://www.python.org/downloads/windows/

Download `Windows installer (64-bit)` with the latest version for a particular OS (recommend at least `3.11`)

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/ccc0b91c-c743-4c1e-bac8-6d9bdde4573a)

- Click **Install Now** and follow the instructions prompted by the Python setup modal. Python will usually be installed in **C:\Users\<username>\AppData\Local\Programs\Python\<Python Version>**
- Remember to tick **“Add python.exe to PATH”**

In case the default PATH is too long or you are an advanced user. Select the option **Customize installation**

In case you forgot to tick the `Add python.exe to PATH`, be sure to manually add this to your environment variable PATH by following these steps

For Windows:

Search for `Edit the system environment variables`

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/02d50469-077a-4b15-81ab-eee71a37cc4e)

Go to `Advanced` > `Environment Variables`

Under the section `System variables` > variable `Path`, add 2 new lines for Python. For example

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/baf3bf4c-0b2f-44a6-a0e2-b98a79172d12)

To verify the Python is installed successfully. You can open CMD and exec the command, it should return the correct version.

```bash
$ python --version
Python 3.11.8
```

# Create the project with all needed test libraries.

Open the IDE (PyCharm)

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/71a14688-b904-4cff-94a6-80c966a93bce)

Create a new project with a Custom environment

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/42dd8673-7063-4ad2-807e-5d42ff77d0bb)

- This sample uses the custom env type `Virtualenv` with the base Python installed on OS (above steps).
- The `Virtualenv` will be initialized in the project, under the directory `.venv`

After creation, the virtual environment should be automatically activated. To check, open Terminal (located at the bottom part of your IDE). In the Terminal, you should see `(.venv)` preceding your current working directory.

![image](https://github.com/NDViet/test-automation-fwk-python/assets/23253546/12f21a6f-663b-448f-a1be-fffdb2d458a4)

We have created the project, created a virtual environment, and successfully activated it. All we have to do is install the libraries using **pip** (a package installer for Python).

For example, from scratch the project is empty, run the `pip` commands below one by one to install these essential libraries.

```bash
pip install robotframework
pip install robotframework-pythonlibcore
pip install robotframework-ride
pip install selenium
```

These libraries will be installed in the isolated `.venv` of our project only.

One good practice is to save the project dependencies in a `requirements.txt` file.

```bash
pip freeze > requirements.txt
```
If while working on the project, you decided to add more libraries, you can re-run the same command to save the newly added libraries.

If you decide to set up the same project on a different machine, or the project with existing `requirements.txt`, you can install all the same dependencies saved in the `requirements.txt` file. Just a single command

```bash
pip install -r ./requirements.txt
```

Create a `.gitignore` file to ignore `Virtualenv` resources and others to reduce the size of the project before pushing to SCM. For example `.gitignore` contains

```bash
.venv
.idea
```

You are able to launch the [RIDE](https://github.com/robotframework/RIDE) (the IDE exclusive for [Robot Framework](https://robotframework.org/) tests) with the `Virtualenv` in the project. For example, open the project in Terminal

```bash
.\.venv\Scripts\activate
ride
```

Or double-click to launch `.venv\Scripts\ride.py`