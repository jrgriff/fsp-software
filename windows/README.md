# Astronomy FSP in South Africa Software Installation (Windows)

This document provides instructions on how to install required software.  Instructions provided are for [Ubuntu](https://ubuntu.com/wsl/docs/stable/howto/install-ubuntu-wsl2/) installed under the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install) (__WSL__).

## Table of contents
1. [conda/mamba and astropy](#condamamba-and-astropy)
2. [Jupyter Notebook](#jupyter-notebook)
3. [SAOImageDS9](#saoimageds9)
4. [TOPCAT](#topcat)
5. [AstroImageJ](#astroimagej)
6. [Aperture Photometry Tool](#aperture-photometry-tool)
7. [IRAF and PyRAF](#iraf-and-pyraf)
8. [File sharing between Windows and Linux](#file-sharing-between-windows-and-linux)
9. [Additional documentation](#additional-documentation)


## conda/mamba and astropy
This installation is done in a WSL terminal.  *`$` indicates a Linux prompt; you do not need to type the `$`, only the command that follows. The __Copy__ button on each box copies just the commands.*

For the purposes of this guide, you will be installing [Miniforge](https://github.com/conda-forge/miniforge), a lightweight version of conda that also provides [`mamba`](https://mamba.readthedocs.io/en/latest/), a faster version of conda.

**To install [Miniforge](https://github.com/conda-forge/miniforge#unix-like-platforms-macos-linux--wsl):**

```console
$ curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
$ bash Miniforge3-$(uname)-$(uname -m).sh
```

The installer may prompt you to initialize conda for your shell; do this, and then also do `mamba init`.

**To create the [astropy](https://www.astropy.org) environment:**

```console
$ mamba create --channel conda-forge --name astropy python=3.12 scipy matplotlib astropy sep ccdproc astroquery notebook
$ mamba activate astropy
```

This installs [astropy](https://www.astropy.org), [SciPy](https://scipy.org), [Matplotlib](https://matplotlib.org), [ccdproc](https://ccdproc.readthedocs.io), [astroquery](https://astroquery.readthedocs.io), Source Extractor in Python ([sep](https://sep.readthedocs.io)) and [Jupyter Notebook](#jupyter-notebook).  Python is held at version 3.12 because some of these packages do not yet work with the newest Python.

To activate the `astropy` environment in the future (for example, if you have just started a new WSL session), type `mamba activate astropy`

**If you created the `astropy` environment from an earlier version of this guide**, it is missing some of these packages and may have a newer Python.  Replace it with:

```console
$ mamba deactivate
$ mamba remove --name astropy --all
$ mamba create --channel conda-forge --name astropy python=3.12 scipy matplotlib astropy sep ccdproc astroquery notebook
$ mamba activate astropy
```

Removing the environment deletes only the software installed in it, not your notebooks or other files.

## Jupyter Notebook
[Jupyter Notebook](https://jupyter.org) lets you run Python interactively in your web browser.  It was installed into the `astropy` environment along with the other packages above.

**To launch Jupyter Notebook**, open a WSL terminal and do:

```console
$ mamba activate astropy
$ cd ~
$ jupyter notebook --no-browser
```

Jupyter will print a few lines ending with a link that looks like `http://localhost:8888/tree?token=...`.  Hold __Ctrl__ and click that link (or copy and paste the whole link into your web browser on Windows) to open Jupyter.  Notebooks you create are saved in the folder you were in when you launched Jupyter; `cd ~` starts it in your Linux home folder, which is much faster than working in your Windows folders under `/mnt/c`.

Leave the terminal window open while you are using Jupyter.  When you are finished, save your notebooks, go back to the terminal and press __Ctrl__+__C__ twice to shut Jupyter down.

## SAOImageDS9
**[DS9](https://sites.google.com/cfa.harvard.edu/saoimageds9)** can be installed both within the WSL as well as natively in Windows.  You need to install DS9 within WSL in order for it to interact with IRAF and PyRAF properly.  To install in WSL, do:

```console
$ sudo apt install saods9
```

After DS9 has installed, type `ds9` to launch.

*If you would like to install DS9 on Windows, visit <https://sites.google.com/cfa.harvard.edu/saoimageds9/download> to get the Windows installer.*

## TOPCAT
First, you will need to install Java.  Use the latest version of __Eclipse Temurin__, a free build of Java that also runs __APT__ (below), which needs a newer Java than the one offered on java.com.

*If you have previously installed Java from java.com, uninstall it first: open __Settings__ → __Apps__ and uninstall every entry named "Java 8 Update …".  APT will keep trying to use that older Java if it is still installed.*

1. Go to <https://adoptium.net/temurin/releases/?os=windows&arch=x64&package=jre> and download the `.msi` installer for __Windows__, __x64__, __JRE__.  Any version listed there will work.
2. Open the downloaded `.msi` file.  On the __Custom Setup__ screen, click each of these items and choose "Will be installed on local hard drive":
   - __Add to PATH__
   - __Associate .jar__
   - __Set JAVA_HOME variable__ *(this one is off by default, and APT needs it)*
3. Click through the rest of the installer.

Then, download the `topcat-full.jar` file from <https://www.star.bris.ac.uk/~mbt/topcat/#standalone>

To launch __TOPCAT__, double-click `topcat-full.jar` after the download has completed and choose "Allow" on any permission prompts you are presented.

## AstroImageJ
Visit <https://astroimagej.com/#download> to download the Windows version of __AstroImageJ__.  

This software runs natively on Windows using the same Java runtime that was installed for TOPCAT.  The installer is hosted on a slow mirror and can take about ~10 minutes to download.  Open the downloaded installer and use the defaults it offers you.  `AstroImageJ` will be available in your __Start__ menu on Windows after installation.

## Aperture Photometry Tool
Download `APT_v3.1.0.zip` ("for Windows machines") from <https://www.aperturephotometry.org/downloads/>

You may need to accept an expired SSL certificate to reach this website.

Extract the contents of the zip file to a location that is convenient for you.  __APT__ is also a Java program (it needs Java 13 or newer, so use the Temurin installed for TOPCAT) and runs from within the folder it is extracted to; navigate to that folder and double-click `APT` (there may also be an `APT.bat` file that can be ignored).

*If APT shows "Error: Could not create the Java Virtual Machine", it found an old Java instead of Temurin.  Uninstall any "Java 8 Update …" entries in __Settings__ → __Apps__, and re-run the Temurin installer (choose __Change__) to make sure __Set JAVA_HOME variable__ is installed.*

## IRAF and PyRAF

To install __IRAF__ and __PyRAF__, run the following command in a WSL terminal:

```console
$ sudo apt install astro-iraf python3-pyraf python3-pyds9
```

To launch IRAF you will need to type `irafcl`.  To launch PyRAF type `pyraf`.

## File sharing between Windows and Linux

To access files in your Linux environment from Windows, or to access files on your Windows host from within the Linux environment, follow the directions outlined here: <https://learn.microsoft.com/en-us/windows/wsl/filesystems>

## Additional documentation

- [Getting started with Linux and bash on WSL](https://learn.microsoft.com/en-us/windows/wsl/tutorials/linux)
- [Managing conda environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
- [Setting up a WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
- [IRAF Community Distribution](https://iraf-community.github.io)
