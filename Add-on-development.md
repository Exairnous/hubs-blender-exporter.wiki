# Setup
While developing a Blender add-on, it is useful to be able to load the add-on directly from the checkout folder without needing to actually installing the add-on in Blender. 

Blender let you set a directory to look for and load add-ons at start time. You can find this setting in the preferences under File Paths -> Scripts. The scripts directory needs to point to a directory that contains an **addons** folder.

You can load your add-on source code using the Blender scripts directory in two ways:

- ### Overriding the Blender user scripts directory
You can override the Blender user scripts directory when launching Blender from a system terminal. This will temporarily use the new directory during the current session.

**MacOS**

`BLENDER_USER_SCRIPTS=full_path_to_/hubs-blender-exporter /Applications/Blender.app/Contents/MacOS/Blender`

**Linux**

`BLENDER_USER_SCRIPTS=full_path_to_/hubs-blender-exporter blender`

- ### Symlinking you add-on to the Blender user scripts directory
If you have already set the scripts preference and you want to keep on using the same directory and load the Hubs add-on from there, you can create a symbolic link pointing to `full_path_to_/hubs-blender-exporter/addons/io_hubs_addon`. This way you will load the Hubs add-on along with any other add-ons that you already had in that directory.

**MacOS and Linux**

`ln -s full_path_to/hubs-blender-exporter/addons/io_hubs_addon full_path_to/blender_user_scrips_dir`

You can set or see the current Blender user scripts in the Preferences -> File Paths -> Scripts

# Code Completion
To enable code completion for the Blender Python API you can install the [Fake Blender Python API module collection]([](https://github.com/nutti/fake-bpy-module/)). You can download the modules using the `setup.sh` script from the repository root or using [pip]([](https://github.com/nutti/fake-bpy-module/#install-via-pip-package)).

# Debugging
You can debug the add-on code with PyCharm or VSCode:

- [Debug with PyCharm](https://code.blender.org/2015/10/debugging-python-code-with-pycharm) **NOTE:** If you are using Blender 2.80+, you need the [updated debugger script](https://github.com/ux3d/random-blender-addons/blob/master/remote_debugger.py)
- [Debug with VSCode](DEBUGGING.md)

# Testing
To run the tests locally, your system should have a blender executable in the path that launches the desired version of Blender.

The latest version of [Yarn](https://yarnpkg.com/en/) should also be installed.

Then, in the tests folder of this repository, `run yarn install`, followed by `yarn run test`.
