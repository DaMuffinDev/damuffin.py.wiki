# 📙 Learn how to use ``damuffin``
### 🌳 Module Tree
📂 - damuffin <br>
├── 📄 - __init__.py <br>
├── 📄 - net.py <br>
├── 📄 - sysinfo.py <br>
└── 📄 - hector.py <br>

### 🌐 ``net.py``
The net module is used for collecting network data.
Some examples of network data you can collected:
* Public IPv4 Address
* IPv4 Addresses
* IPv6 Addresses
* Network Profiles
* Previously connected networks and their passwords.
* Physical Address
* Receive and Transmit Rate of the current connected Wi-Fi.

#### Importing
``` py
from damuffin import net
import damuffin.net as net
```

#### Collecting network data.
``` py
# Get Network Data
netdata = net.Network()

# Get Private IP
private_ip = netdata.private_ip
if private_ip == netdata.NOT_CONNECTED:
&emsp print("Unable to get an accurate Private IP.")

# Convert Network Data to a JSON File
netdata.to_json(filename="network.json", dir="./")
```