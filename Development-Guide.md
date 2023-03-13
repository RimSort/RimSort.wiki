## Development

#### Introduction

RimSort is built in Python using the [PySide2](https://pypi.org/project/PySide2/) library and packaged for Mac, Linux, and Windows.

#### Setting up Python & dependencies

* [Python](https://www.python.org/): programming language used to develop RimSort. Install version `3.9.6` if possible. You can do this by first installing [HomeBrew](https://docs.brew.sh/Installation) and then running `brew install python@3.9`.
* [PyInstaller](https://pyinstaller.org/en/stable/): packages application for distribution. Install version `5.7.0` if possible. You can do this by running `pip3 install PyInstaller==5.7.0`.
* [PySide2](https://pypi.org/project/PySide2/): GUI toolkit for building the application. Install version `5.15.2.1` if possible. You can do this by running `pip3 install PySide2==5.15.2.1`.
* [steam](https://pypi.org/project/steam/): Steam module included to be used for the WebAPI calls in the "Dynamic Query" feature. You can do this by running `pip3 install steam`.
* [toposort](https://pypi.org/project/toposort/): sort mods! Install version `1.9` if possible. You can do this by running `pip3 install toposort==1.9`.
* [xmltodict](https://pypi.org/project/xmltodict/): parse RimWorld `xml` files. Install version `0.13.0` if possible. You can do this by running `pip3 install xmltodict==0.13.0`.

You can install all of the above dependencies by executing the command at the project root: 

`pip install -r requirements.txt`

#### Rimsort also depends on the following submodule:

* [SteamworksPy](https://github.com/philippj/SteamworksPy): for interactions with the local Steam client

* You can configure this submodule with the following command:

`git submodule update --init --recursive`


#### Alternatively, building SteamworksPy:

Reference: https://philippj.github.io/SteamworksPy/

* On Linux, you need `g++'. It worked right out of the box for me on Ubuntu.
    * Just run the included script: `python3 build_steamworkspy.py`

* On MacOS, this is not yet implemented. Please see the reference material above for manual instruction.

* On Windows, you need to get Visual Studio & Build Tools for Visual Studio:
    * https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022
    * From RimSort directory using CMD or PowerShell, execute `build_swp_setup64.bat` (or `build_swp_setup32.bat` if... for whatever reason...)
    * Just run the included script: `python3 build_steamworkspy.py`

#### Running the App

First, clone this repository to a local directory.
Then, from the project root, execute `python3 app.py`

#### Packaging the App

First, clone this repository to a local directory.

* Packaging with `pyinstaller`: 
    * From the project root, execute `pyinstaller app.spec app.py` - this will compile a binary release for your platform.
    * You can find the bundled application by navigating to `./dist/app.app`

#### Developing Features

Please discuss with maintainers first, but we are tracking features and issues related to RimSort in the Github repo's "Issues" tab

#### Misc Coding Style

* The preferred Python formatter is: black (`pip3 install black`)
    * Here is a nice little article for VSCode: https://dev.to/adamlombard/how-to-use-the-black-python-code-formatter-in-vscode-3lo0
* The preferred Docstring format is: [Sphinx reST](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html)
* Type annotations should be added to function/method signatures
* We use [Mypy](https://mypy.readthedocs.io/en/stable/) for static type checking.
    *  You can install all of the `types-*` packages needed to help ensure compliance with your contribution: `pip install -r mypy_types.txt`
