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

If you get a `Compilation failed (return status=1)` error when running `pm.find_MAP()` in the test notebook, first try opening up a new terminal/Anaconda prompt, activating your `phys201` environment, launching JupyterLab, and trying again.  This error might occur if you have not restarted your terminal/Anaconda prompt after installing the environment.