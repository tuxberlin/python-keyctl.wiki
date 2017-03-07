Welcome to the python-keyctl wiki!

## Usage

Get all keys:
```python
from keyctl import Key
keylist = Key.list()
for mykey in keylist:
    print mykey.id
```

Read existing key:
```python
from keyctl import Key
mykey = Key(123)
print mykey.name
print mykey.data
print mykey.data_hex
```

Find key by name:
```python
from keyctl import Key
mykey = Key.search('test key')
print mykey.id
```

Add key:
```python
from keyctl import Key
mykey = Key.add('test key', 'test content')
print mykey.id
```

Delete key:
```python
from keyctl import Key
mykey = Key(123)
mykey.delete()
```

Update key:
```python
from keyctl import Key
mykey = Key(123)
mykey.update('new content')
```

## GUI

To open the GUI, run the installed command.
```
$ keyctlgui
```

![GUI Screenshot](/tuxberlin/python-keyctl/wiki/images/screenshot.jpg)
