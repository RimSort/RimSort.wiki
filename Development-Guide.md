## Development

### Quick Start

#### Introduction

* RimSort is built in Python using the [PySide2](https://pypi.org/project/PySide2/) module, as well as several others. RimSort packaged for Mac, Linux, and Windows.

* For a (mostly automated) experience building RimSort, please execute the provided script:
    * Prerequisites:
        * Linux users need `g++` compiler (just get your distro's build tools - i.e. `build-essential`, etc)
        * MacOS users need Xcode command line tools
        * Windows users need to install VS build tools
        * See [Building SteamworksPy from Source](https://github.com/oceancabbage/RimSort/wiki/Development-Guide#building-steamworkspy-from-source) for supplemental information regarding this.
    * Run `python3 distribute.py`
        * This will build RimSort for your platform and output a "binary" in `dist`

### Manually building

* RimSort also depends on the following submodules (run `git submodule update --init --recursive` to initiate/update):
    * [steamfiles](https://github.com/twstagg/steamfiles): used to parse Steam client acf/appinfo/manifest information
    * [SteamworksPy](https://github.com/philippj/SteamworksPy): used for interactions with the local Steam client
        * SteamworksPy is a python module built to interface directly with the [Steamworks API](https://partner.steamgames.com/doc/api)
        * This allows certain interactions with the local Steam client to be initiated through the Steamworks API via Python (such as subscribing/unsubscribing to/from Steam mods via RimSort)

#### Setting up Python & dependencies

* RimSort uses Python, and depends on several Python modules:
    * [Python](https://www.python.org/): programming language used to develop RimSort. Install version `3.9.6` if possible. You can do this by first installing [HomeBrew](https://docs.brew.sh/Installation) and then running `brew install python@3.9`.
    * [natsort](https://pypi.org/project/natsort/): used for "naturally sorting" lists of folders
    * [PyInstaller](https://pyinstaller.org/en/stable/): packages application for distribution. Install version `5.7.0` if possible. You can do this by running `pip3 install PyInstaller==5.7.0`.
    * [PySide2](https://pypi.org/project/PySide2/): GUI toolkit for building the application. Install version `5.15.2.1` if possible. You can do this by running `pip3 install PySide2==5.15.2.1`.
    * [steam](https://pypi.org/project/steam/): Steam module included to be used for the WebAPI calls in the "Dynamic Query" feature. You can do this by running `pip3 install steam`.
    * [toposort](https://pypi.org/project/toposort/): sort mods! Install version `1.9` if possible. You can do this by running `pip3 install toposort==1.9`.
    * [xmltodict](https://pypi.org/project/xmltodict/): parse RimWorld `xml` files. Install version `0.13.0` if possible. You can do this by running `pip3 install xmltodict==0.13.0`.

* You can install all of the above dependencies by executing the command at the project root: 
    * `pip install -r requirements.txt`

* If you are using a Mac with an Apple M1/M2 CPU, PySide2 is not supported for arm64 upstream yet. The following instructions also work for i386, if you would rather use MacPorts over Homebrew or another method. Consider the following:
    * `sudo port install python39 py39-pip py39-pyside2`
    * `sudo port select --set pip3 pip39`
    * `sudo port select --set python3 python39`
    * `pip install -r requirements_darwin_arm64.txt`

* Mac users should also keep in mind that Apple has it's own Runtime Protection called [Gatekeeper](https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web)
    * This can cause issues when trying to run RimSort (or execute dependent libs)!
    * You can circumvent this issue by using `xattr` command to manually whitelist:
        * `xattr -d com.apple.quarantine RimSort.app`
        * `xattr -d com.apple.quarantine libsteam_api.dylib`

#### Setting up steamfiles module

* You can setup this module using the provided script:
    * `python3 build_steamfiles.py`

#### Using SteamworksPy binaries:

* You can configure this submodule with the following command:
    * `git submodule update --init --recursive`

* For RimSort to actually USE the SteamworksPy module, you need the compiled library for your platform, as well as the binaries from the steamworks SDK in the RimSort project root - in conjunction the python module included at: `SteamworksPy/steamworks`, which also needs to be copied to the project root.
    * Repo maintainers will provide pre-built binaries for the `SteamworksPy` library, as well as the redistributables from the steamworks-sdk in-repo as well as in in each platform's respective Release. 

#### Building SteamworksPy from source:

This is an _**OPTIONAL**_ step. You do not _**NEED**_ to do this - there are already pre-built binaries available for usage in-repo as well as in each platform's respective Release. Please do not attempt to commit/PR an update for these binaries without maintainer consent - these will not be approved otherwise.

Reference: https://philippj.github.io/SteamworksPy/

* On Linux, you need `g++'. It worked right out of the box for me on Ubuntu.
    * Just run the included script: `python3 build_steamworkspy.py`

* On MacOS, you need Xcode command line tools. Then, you can compile directly with the script (without a full Xcode install):
    * Just run the included script: `python3 build_steamworkspy.py`

* On Windows, you need to get Visual Studio & Build Tools for Visual Studio:
    * https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022
        * When you run the downloaded executable, it updates and runs the Visual Studio Installer. To install only the tools you need for C++ development, select the "Desktop development with C++" workload. Alternatively, just install VS Community 2022 with the standard loadset.
    * From RimSort directory using CMD or PowerShell, execute `build_swp_setup64.bat` (or `build_swp_setup32.bat` if... for whatever reason...)
    * Just run the included script: `python3 build_steamworkspy.py`

#### Running RimSort from source
1. Clone this repository to a local directory.
2. Ensure you have completed the prerequisite steps above.
3. From the project root, execute `python3 RimSort.py`

#### Packaging RimSort

1. First, clone this repository to a local directory.
2. Packaging with `pyinstaller`: 
    * From the project root, execute `pyinstaller platform_SYSTEM.spec` where `SYSTEM` is your platform - this will compile a binary release for your platform.
    * You can find the bundled application by navigating to `./dist/`

#### Developing Features

Please discuss with maintainers first, but we are tracking features and issues related to RimSort in the Github repo's "Issues" tab

#### Misc Coding Style

* The preferred Python formatter is: black (`pip3 install black`)
    * Here is a nice little article for VSCode: https://dev.to/adamlombard/how-to-use-the-black-python-code-formatter-in-vscode-3lo0
* The preferred Docstring format is: [Sphinx reST](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html)
* Type annotations should be added to function/method signatures
* We use [Mypy](https://mypy.readthedocs.io/en/stable/) for static type checking.
    *  You can install all of the `types-*` packages needed to help ensure compliance with your contribution:
        * `pip install -r mypy_types.txt`

#### Misc information

* On MacOS, to see open sockets, use: `netstat -anvp tcp | awk 'NR<3 || /LISTEN/'`
