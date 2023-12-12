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

## Setting up an Event-Handler
You can define your own eventhandler function that receives events from MOKKA or from other modules.
```python
def myEventHandler(event):
    print(event)

mokkalib.setEventHandler(myEventHandler)
```

## Check if another module is running
```python
result = mokkalib.moduleIsRunning('MODULEIDENT')
```
Will return if the requested module is currently running. Note: Unless defined as secondparameter, the it will only check for the module running in the same workspace as the requesting module.
