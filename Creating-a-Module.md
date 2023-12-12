Basically any Python script can be a module for MOKKA. The only requirement is, that there is a `mokka.toml` file in the root directory of your script. Keep in mind, that each module runs in a python virtual environment. So if there are any dependencies, these have to be listed at the install section of the mokka.toml.

## A basic mokka.toml can look like this
```toml
[GENERAL]
title = "Your module title"
ident = "uniqueident"
exec = "init.py"
python = "bin/python"

[INSTALL]
options.myoption = "Test"
options.anotheroption = 1
piplibs = [
    'GitPython'
]


```
The example above assumes, that your main script file is called `init.py` and that your script requires the GitPython library, that will be automatically installed on installation of your module.