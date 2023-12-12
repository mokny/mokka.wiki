To communicate with other processes, you need to import ```mokkalib``` at least in the main file of your python project.

Use:
```python
import mokkalib
```

Thereafter the library has to be initialized. IMPORTANT: This MUST be done from the main file of your project.

Use:
```python
mokkalib.init()
```

Basically that's it. Now you can use the builtin functions.

## Options
Options are Strings/Ints/Floats/... that are stored locally by mokka and can be written and read by the module.
```python
mokkalib.setOption('MYOPTION', 'My Value')
result = mokkalib.getOption('MYOPTION')
```
Be advised, that the variable type of your option may change if the user changes the option via the commandline. So checking and converting is required.