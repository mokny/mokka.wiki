## Importing the library
On installation of your module, the mokkalib.py will be automatically copied to the root folder of your project.
The file must be imported AND initialized in the main script of the module
Use:
```python
import mokkalib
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