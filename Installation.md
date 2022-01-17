# Preliminaries

## Windows

Make sure your system is up-to-date by running Windows Update.  These instructions have been tested on Windows 10, though we expect them to work on Windows 11 as well.

## MacOS 

First make sure you are running the latest version of MacOS available for your computer.  These instructions have been tested only on the latest version, Monterey (version 12).  In our experience, it can be tricky to get `pymc3` working with MacOS version 10.15 or earlier.  To update, go to the Apple menu, click on System Preferences, and then click on Software Update.

Next make sure you have the Xcode command-line tools installed.  Open a terminal and type 
```
xcode-select --install
```
This will install the command-line tools.  You might get an error saying the tools are already installed.  In that case, make sure they are up to date by going to Software Update (see above) and upgrading to the latest version.

Note that you do *not* need to install the full Xcode system (which takes up many gigabytes of space and a long time to download).  You just need the Xcode command-line tools, which will provide you with a C++ compiler (needed for `pymc3`) and `git`, among other useful tools.

## Linux

You'll need to install a C++ compiler.  On Debian-based distributions (Debian, Ubuntu, Pop_OS!, etc), do
```
sudo apt install g++
```

# Install Anaconda

If you have not already installed Anaconda on your computer, download the individual edition of Anaconda from https://www.anaconda.com/products/individual.  This version is free and open-source, and you should not have to register or pay to download it (a window might pop up after download asking you to enter your email address, but you don't have to do this&mdash;the download is happening in the background).

Run the installer and install.  This will take a few minutes.  Afterward, Python will be installed on your computer, along with standard packages.

Notes:

- If you have previously installed Anaconda, make sure your installation is up to date by opening an Anaconda prompt Windows) or terminal (MacOS and Linux) and typing
   ```
   conda update -n base conda
   ```
   before proceeding.

- If you run the installer on a recent Mac with Apple Silicon hardware (the M1 chip), you may be asked whether you want to install Rosetta.  Say "yes".  Rosetta translates Intel-based machine code to code that the new M1 processor can run.  Anaconda currently does not have a native M1 build, so Rosetta is necessary to get it to install.  You can nonetheless run native M1 code by following the tips we've added below.
    
# Install packages needed for data analysis

We will set up a new [environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) that contains all of the packages you will need for the course assignments. This environment is named `phys201` by default. Keeping everything in its own environment ensures that what you run for the class doesn't affect any other Python programs you're working with (which live in separate environments).  Also, if anything breaks, you can always delete the `phys201` environment and reinstall it.  

Download the environment file corresponding to your operating system and save it as `environment.yml`: 

- <a href="https://raw.githubusercontent.com/phys201/data-analysis-in-python/main/environments/environment-windows.yml" download>Environment file for Windows</a>.
- <a href="https://raw.githubusercontent.com/phys201/data-analysis-in-python/main/environments/environment-macos.yml" download>Environment file for MacOS</a>. Should work for all Macs, either Intel-based or Apple Silicon-based (M1).
- <a href="https://raw.githubusercontent.com/phys201/data-analysis-in-python/main/environments/environment-macos-m1.yml" download>Environment file for Macs with M1 chip</a>.  This version is experimental but should lead to better performance on the M1 than the environment listed above (about 20-100% speedup in sampling based on our crude tests).  It uses packages that are compiled and optimized for the M1 chip (note that this environment will therefore not work on Intel-based Macs).  You might encounter some bugs along the way, since the Python packages that are compiled for the M1 aren't as well tested.
- <a href="https://raw.githubusercontent.com/phys201/data-analysis-in-python/main/environments/environment-macos.yml" download>Linux environment file</a>. Currently the same as the MacOS environment file.

Then open an Anaconda prompt (Windows) or a terminal (MacOS and Linux).  Change to the directory where you put "environment.yml":

- Windows: for example, if you saved the file in `C:\Users\me\Downloads`, then type
   ```
   cd C:\Users\me\Downloads
   ```
- MacOS and Linux: For example, if you saved the file to your Downloads folder, then type
   ```
   cd ~/Downloads
   ```

Then run
```
conda env create -f environment.yml
```

This may take a few minutes.  Once conda completes the installation successfully, close the Anaconda prompt or terminal and open a new one.  

# Installing `git`

We will use `git` for revision control, particularly during the final project. But you may also use it before then as well.  For example, you can use `git` to download all the files in this repository and keep them up to date.

- Windows: Download and install the latest version of Git for Windows from https://git-scm.com/download/win.
- MacOS: `git` should have already been installed when you installed the Xcode command-line tools.
- Linux: On Debian-based systems, run `sudo apt install git`. 

You may also wish to install GitHub desktop, a GUI for working with `git` and GitHub (which you will use to collaborate on your final project).  Download it from https://desktop.github.com/ (MacOS and Windows only).

# Next steps

Proceed to [Running JupyterLab](https://github.com/phys201/data-analysis-in-python/wiki/Getting-started#running-jupyterlab).
