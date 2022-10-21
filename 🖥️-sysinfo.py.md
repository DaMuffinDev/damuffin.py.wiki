## About
The sysinfo submodule is used for collecting system data. This includes data such as, ram count, GPU, CPU, OS, etc...

## Importing
``` py
from damuffin import sysinfo
import damuffin.sysinfo as sysinfo
```

## Collecting System Information
``` py
# Initializing sysinfo (Call this only once)
sysinfo.init()

# Getting System Info
info = sysinfo.System() # This class contains all the information you need

# Converting the system information to JSON
info.to_json(filename='System Info.json', dir="./", pretty=True)

# Converting the system information to a hexed JSON
# Setting hexify to true means you want to convert all system info
# to is hexed. Hex Glue is what connects the hex values together.
# In this case each hex value is separated with one backslash.
# You can use any value you like to glue the hexes together.
info.to_json(filename="System Info Hexed.json', dir="./', pretty=True, hexify=True, hex_glue=r"\")
```