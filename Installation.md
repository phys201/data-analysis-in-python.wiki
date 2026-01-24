# Preliminaries

## Windows

Make sure your system is up-to-date by running Windows Update.  These instructions have been tested on Windows 11 Pro.

## MacOS 

First make sure you're running the latest version of MacOS.  These instructions have been tested only on Tahoe (version 26).  They might work on earlier versions.  If not, update MacOS by going to the Apple menu, click on System Preferences, and then click on Software Update.

Next, make sure you have the Xcode command-line tools installed.  Open a terminal and type 
```
xcode-select --install
```
This will install the command-line tools.  You might get an error saying the tools are already installed.  In that case, make sure they are up to date by going to Software Update (see above) and upgrading to the latest version.

Note that you do *not* need to install the full Xcode system (which takes up many gigabytes of space and a long time to download).  You just need the Xcode command-line tools, which will provide you with a C++ compiler (needed for `pymc`) and `git`, among other useful tools.

## Linux (including Windows Subsystem for Linux)

You'll need to install a C++ compiler.  On Debian-based distributions (Debian, Ubuntu, Pop_OS!, etc), do
```
sudo apt install g++
```

# Install Miniforge

If you haven't already installed Miniforge on your computer, download the Miniforge installer from https://conda-forge.org/download/.  Miniforge is free and open source software.  Remember to pick the correct installer for your computer architecture (see Notes).  

- On Windows, run the installer by double-clicking on the downloaded file.  Make sure to check the box that says &ldquo;create shortcuts&rdquo;.

- On MacOS and Linux, open a terminal window and navigate to the folder with the downloaded installer:
     ```
     cd ~/Downloads
     ```
  Then run the installer by typing
     ```
     bash [INSTALLER_NAME]
     ```
  where [INSTALLER_NAME] is the filename of the installer.  For example, if you downloaded the Apple Silicon version, type
     ```
     bash Miniforge3-Darwin-arm64.sh
     ```
  You'll be asked to accept the license agreement and confirm the installation location.  At the end, when you are asked &ldquo;Do you wish to update your shell profile to automatically initialize conda?&rdquo;, type &ldquo;yes&rdquo;.  Then close your terminal and open a new one. 

The installation will take a few minutes.  Afterward, Python will be installed on your computer, along with standard packages.

Notes:

- If you have a recent Mac (made anytime in the last 5 years), you will almost certainly want to download the &ldquo;arm64 (Apple Silicon)&rdquo; version.  While the &ldquo;x86_64 (Intel)&rdquo; version will install and run on Macs with Apple Silicon (M1, M2, M3, M4, M5 processors), all your code will run much more slowly because your computer is using Rosetta to translate the Intel-based machine code to code that your computer can run.

- If you have previously installed Miniforge, make sure your installation is up to date by opening an Miniforge prompt (Windows) or terminal (MacOS and Linux) and typing
   ```
   conda update -n base conda
   ```
    
# Install packages needed for data analysis

We'll set up a new [environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) that contains all of the packages you will need for the course assignments. This environment is named `phys201` by default. Keeping everything in its own environment ensures that what you run for the class doesn't affect any other Python programs you're working with (which live in separate environments).  Also, if anything breaks, you can always delete the `phys201` environment and reinstall it.  

Download the <a href="../releases/latest/download/environment.yml" download>environment file</a> and save it as `environment.yml` (clicking on the link should automatically save the file). This environment file should work on all platforms.

Then open a Miniforge prompt (Windows) or a terminal (MacOS and Linux).  Change to the directory where you put `environment.yml`:

- Windows: for example, if you saved the file in `C:\Users\me\Downloads`, type
   ```
   cd C:\Users\me\Downloads
   ```
- MacOS and Linux: for example, if you saved the file to your Downloads folder, type
   ```
   cd ~/Downloads
   ```

Then run
```
conda env create -f environment.yml
```

This may take a few minutes.  Once conda completes the installation successfully, close the Miniforge prompt or terminal and open a new one.  

# Installing `git`

We will use `git` for revision control, particularly during the final project. But you may also use it before then as well.  For example, you can use `git` to download all the files in this repository and keep them up to date.

- Windows: Download and install the latest version of Git for Windows from https://git-scm.com/download/win.
- MacOS: `git` should have already been installed when you installed the Xcode command-line tools.
- Linux (or Windows Subsystem for Linux): On Debian-based systems, run `sudo apt install git`. 

You may also wish to install GitHub desktop, a GUI for working with `git` and GitHub (which you will use to collaborate on your final project).  Download it from https://desktop.github.com/ (MacOS and Windows only).

# Next steps

Proceed to [Running JupyterLab](https://github.com/phys201/data-analysis-in-python/wiki/Getting-started#running-jupyterlab).
