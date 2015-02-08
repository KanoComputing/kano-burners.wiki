Mac OS
======

To ensure you receive accurate and reliable hardware results while testing, I recommend developing Kano Burner on a native machine. If you prefer a virtualised environment, test the application thoroughly.

### Tool Dependencies

The project will require you to install a few dependencies before starting to develop. 

```
# Install PyQt4
brew install pyqt

# Install PySmartDL, because of its own dependencies - easier this way
sudo pip install pysmartdl

# Install PyInstaller to build the project
sudo pip install pyinstaller
```

The application also uses the following tools which should be installed by default.

`awk` `dd` `df` `diskutil` `grep` `gzip` `kill` `osascript` `pgrep`

Now simply `git clone` the repo and happy coding!

Do not forget to run `kano-burner` with `sudo`!


### Building with PyInstaller

Using `PyInstaller` and the build scripts in [build/osx](https://github.com/KanoComputing/kano-burners/tree/master/build/osx), the application can be packaged as a single `.app` bundle and will run as a normal Mac app. 

There are 4 easy steps to building:

**1. Disable debugger outputs for distribution**

If you're building for distribution, do not forget to turn off debugger outputs in [src/common/utils](https://github.com/KanoComputing/kano-burners/blob/master/src/common/utils.py#L30).

Only keep this setting ON if you're testing the build (highly recommended).

**2. Generate `Kano Burner.spec` file**
```
# Go to build/osx
cd build/osx

# Run make-spec.sh
./make-spec.sh
```

**3. Customise `Kano Burner.spec`**

- Edit the `pathex` field in the `Analysis` object to point at the repo, e.g. `pathex=['/Users/username/Kano/kano-burners']`

- Copy everything from [build/include.py](https://github.com/KanoComputing/kano-burners/blob/master/build/include.py) and paste into `Kano Burner.spec` between the `Analysis` and `PYZ` objects.

Example [OSX Kano Burner.spec](https://github.com/KanoComputing/kano-burners/wiki/Example-PyInstaller-spec-files#mac-os)

**4. Run the build script**
```
# From build/osx run WITHOUT SUDO!
# I recommend reading the script beforehand
./build.sh
```

You will now find the application in the folder `Kano Burner` on the Desktop and it will have the Kano SD card icon. You do not need the console executable or the `build` folder. For distribution, put the application in a `.dmg` and upload.



Linux
=====

To ensure you receive accurate and reliable hardware results while testing, I recommend developing Kano Burner on a native machine. If you prefer a virtualised environment, test the application thoroughly.

### Tool Dependencies

The project will require you to install a few dependencies before starting to develop. 

```
# Install PyQt4
sudo apt-get install python-qt4

# Install PySmartDL, because of its own dependencies - easier this way
sudo pip install pysmartdl
```

The application also uses the following tools which should be installed by default.

`awk` `dd` `df` `eject` `fdisk` `grep` `gzip` `kill` `mkdosfs` `parted` `pgrep` `umount` 

Now simply `git clone` the repo and happy coding!

Do not forget to run `kano-burner` with `sudo`!



Windows
=======

To ensure you receive accurate and reliable hardware results while testing, I recommend developing Kano Burner on a native machine. If you prefer a virtualised environment, test the application thoroughly.

### Tool Dependencies

The project will require you to install a few dependencies before starting to develop. 

- Download from link: [Python2.7.8 x32](https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi) (do not forget to tick `Add 'python' to path` during installation)
- Save file [get-pip.py](https://bootstrap.pypa.io/get-pip.py) and run in `cmd` with `python get-pip.py`
- Add pip to path by running `python C:\Python27\Tools\Scripts\win_add2path.py` and restart `cmd`
- Download the following modules from [Unofficial Windows Binaries for Python Extension Packages
by Christoph Gohlke](http://www.lfd.uci.edu/~gohlke/pythonlibs):
 * `pywin32‑219‑cp27‑none‑win32.whl`
 * `futures‑2.2.0‑py2‑none‑any.whl`
 * `PyQt4‑4.11.3‑cp27‑none‑win32.whl`
- Install the downloaded packages with `pip install [path_to_module]`
- Finally, install `PyInstaller` with `pip install pyinstaller`
- It may be required to run `python C:\Python27\Scripts\pywin32_postinstall.py -install` in case of import errors because of `win32com` when running the burner from source


### Building with PyInstaller

Using `PyInstaller` and the build scripts in [build/windows](https://github.com/KanoComputing/kano-burners/tree/master/build/windows), the application can be packaged as a single `.exe` bundle and will run as a normal Windows app.

There are 4 easy steps to building:

**1. Disable debugger outputs for distribution**

If you're building for distribution, do not forget to turn off debugger outputs in [src/common/utils](https://github.com/KanoComputing/kano-burners/blob/master/src/common/utils.py#L30).

Only keep this setting ON if you're testing the build (highly recommended).

**2. Generate `Kano Burner.spec` file**
```
# Go to build/windows
cd build/windows

# Run make-spec.bat
make-spec.bat
```

**3. Customise `Kano Burner.spec`**

- Edit the `pathex` field in the `Analysis` object to point at the repo, e.g. `pathex=['C:\\Kano\\kano-burners']`

- Copy everything from [build/include.py](https://github.com/KanoComputing/kano-burners/blob/master/build/include.py) and paste into `Kano Burner.spec` between the `Analysis` and `PYZ` objects.

Example [Windows Kano Burner.spec](https://github.com/KanoComputing/kano-burners/wiki/Example-PyInstaller-spec-files#windows)

**4. Run the build script**
```
# I recommend reading the script beforehand
build.bat
```

You will now find the application in the folder `Kano Burner` on the Desktop and it will have the Kano SD card icon. You do not need the console executable or the `build` folder. For distribution, put the application in a `.zip` and upload.



# Project details