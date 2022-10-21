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
info.to_json(filename="System Info Hexed.json', dir="./", pretty=True, hexify=True, hex_glue=r"\")
```

## sysinfo.System() options
``` py
# Names
username # Current User
hostname # Computers / Machines Name

# Specs
CPU # Computers Central Processing Unit
GPU # Computers Graphics Processing Unit
RAM # Computer RAM Count

# OS
os_name # Name of Operating System
os_version # Version of Operating System
os_manufacturer # Manufacturer of the Operating System
os_configuration # Configuration of the Operating System
os_built_type # Build Type of the Operating System

# Product Details
registered_owner # Computer Owners Email
product_id # Id of the Computer
orginal_install_date # Date of installation

# System
system_boot_time # How long it takes the System to Boot Up
system_manufacturer # Computer Manufacturer
system_model # System Model

# BIOS & Important System Directories
bios_version # Version of the Computer's BIOS
windows_directory # Directory to the base Windows Folder
system_directory # Directory to System32
boot_device # Boot Path

# Time & Language
system_locale # System Language
input_locale # User Inputed Language
time_zome # Computers set Time Zone

# Memory
total_physical_memory # Total Computer Memory
available_physical_memory # Amount of the currently Available Memory
virtual_memory_max_size # Max Capacity of Virtual Memory
virtual_memory_available # Currently Available Virtual Memory
virual_memory_in_use # Current Amount of Virtual Memory In Use

# Misc
page_file_location
domain
logon_server

```