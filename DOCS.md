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

# Net gets the Public IP Address from 3 different sources. If they are 
# not all the same, then suspected_vpn is set to True.
# Sources:
    # 1 - bash: 'curl ifconfig.me'
    # 2 - ipify: 'request.get(<ipify>)'
    # 3 - seeip: 'request.get(<seeip>)'

# Get Public IP [Requires Internet Connection]
public_ips = netdata.public_ips

if public_ips != {}: # Not Connected
    if netdata.suspected_vpn:
         print("A VPN Is Enabled!"); return
    print("Unable to detect a VPN.")

# Get Private IP
private_ip = netdata.private_ip
if private_ip == netdata.NOT_CONNECTED:
    print("Unable to get an accurate Private IP.")
```