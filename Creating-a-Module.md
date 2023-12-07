Basically any Python script can be a module for MOKKA. The only requirement is, that there is a `mokka.toml` file in the root directory of your script.

## A basic mokka.toml can look like this
```toml
[GENERAL]
title = "Your module title"
ident = "uniqueident"
exec = "init.py"
python = "bin/python"

[INSTALL]
piplibs = [
    'GitPython'
]
```