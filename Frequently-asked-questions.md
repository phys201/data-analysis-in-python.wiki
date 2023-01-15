# Installation

## Why do I get an `invalid active developer path` error after installation on MacOS?

The message might look like the following:
```
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), 
missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun
```

You need to install the Xcode tools. Note that each time you update MacOS, you need to reinstall the tools. From the terminal, type
`xcode-select --install`
See [this StackExchange answer](https://apple.stackexchange.com/a/254381) for more information.


## Why do I get a `Compilation failed` error when running the test notebook

If you get a `Compilation failed (return status=1)` error when running `pm.findMAP()` in the test notebook, first try opening up a new terminal/Anaconda prompt, activating your `phys201` environment, launching JupyterLab, and trying again.  This error might occur if you have not restarted your terminal/Anaconda prompt after installing the environment.

This error might also occur if you are running a recent (11th generation or later) Intel processor on Windows.  To check your processor type, go to System Information and check your CPU type (use [this guide](https://www.intel.com/content/www/us/en/processors/processor-numbers.html) to figure out what generation you are running).  If you are running an 11th generation or later, you'll need to install a more recent C++ compiler to get `pymc` to work.  Follow the instructions below to do this:

1. Install the chocolatey package manager by following the instructions [here](https://chocolatey.org/install)
2. In a new command prompt, run `choco install mingw`
Open an Anaconda prompt and run `conda activate phys201`
3. Type `conda remove m2w64-toolchain`
4. Try running the test notebook again.  If you get an import error when loading `arviz` and/or `pymc`, then from your prompt, run `pip install pymc3` and `pip install arviz`.  If you don't get any errors, you don't need to run this last step.

Alternatively, if you are running an 11th gen Intel processor or later, you can try the environment file [here](https://github.com/pymc-devs/pymc/issues/4937#issuecomment-1023429443) to get things working.
