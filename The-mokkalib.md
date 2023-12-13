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

## Check if a module is installed
```python
result = mokkalib.moduleExists('MODULEIDENT')
```
Will return if the requested module exists. Note: Unless defined as secondparameter, the it will only check for the module exists in the same workspace as the requesting module.

## Install another module
```python
mokkalib.install('PATH')
```
This will install a module. The path can either be the ident from the marketplace or an url pointing to a zip file or a local path. The module will be installed into the same workspace unless defined a custom workspace as 2nd parameter.

## Run another module
```python
mokkalib.runModule('MODULEIDENT')
```
The module will run in the same workspace as the requesting module, unless a custom workspace was defined as second parameter.

## Getting the output of another module
```python
log = mokkalib.getLog('MODULEIDENT')
```
Unless defined as second parameter, the logs will be displayed from a module running in the same workspace.

## Kill another module
```python
mokkalib.kill('MODULEIDENT')
```
The module will be killed from the same workspace as the requesting module, unless a custom workspace was defined as second parameter.

## Removing another module
```python
mokkalib.remove('MODULEIDENT')
```
The module will be removed from current workspace unless a custom workspace was defined as second parameter.

## Getting the current workspace name
```python
result = mokkalib.getWorkspace()
```

## Getting version information
```python
result = mokkalib.getVersion()
print(result['DAEMON'])
print(result['LIB'])
```

## Getting the base path (mokkabase)
```python
result = mokkalib.pathBase()
```

## Getting the API Url
```python
result = mokkalib.getAPI()
```

## Trigger a global event
```python
mokkalib.triggerGlobalEvent('MESSAGE')
```
This will trigger a global event that will be received by all modules in all workspaces. MESSAGE can be of any type.

## Create a workspace
```python
mokkalib.workspaceCreate('WORKSPACENAME')
```

## Delete a workspace
```python
mokkalib.workspaceRemove('WORKSPACENAME')
```