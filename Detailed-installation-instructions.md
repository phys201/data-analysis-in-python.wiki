# Windows

## Preliminaries

Make sure you have installed all operating system updates.  These instructions have been tested on Windows 10, though we expect them to work on Windows 11 as well.  

## Install Anaconda

Download the individual edition of Anaconda from https://www.anaconda.com/products/individual.  This version is free and open-source, and you should not have to register or pay to download it (a window might pop up after download asking you to enter your email address, but you don't have to do this&mdash;the download is happening in the background).

Run the installer and install.  This will take a few minutes.  Afterward, Python will be installed on your computer, along with standard packages.

## Install packages needed for data analysis

We will set up a new [environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) that contains all of the packages you will need for the course assignments.  Download the <a id="raw-url" href="https://raw.githubusercontent.com/phys201/data-analysis-in-python/main/environments/environment-windows.yml" download>windows environment file</a> and save.  Then open an Anaconda prompt window.  Change to the directory where you put your environment file.  For example, if you saved the file in `C:\Users\me\Downloads`, then type
```
cd C:\Users\me\Downloads
```
Then run
```
conda env create -f windows-environment.yml
```
This may take a few minutes.  Once conda completes the installation successfully, close the Anaconda prompt and open a new one.  Proceed to [Running JupyterLab](https://github.com/phys201/data-analysis-in-python/wiki/Getting-started#running-jupyterlab).
