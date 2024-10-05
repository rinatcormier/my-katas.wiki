# Fast way
> Goto [vpnbook.com/#openvpn](https://www.vpnbook.com/#openvpn), and download US1. Extract the zip file. Then, in that directory, execute the following: `sudo apt-get -y install openvpn network-manager-openvpn network-manager-openvpn-gnome; sudo nmcli connection import type openvpn file vpnbook-us1-udp25000.ovpn; nmcli connection modify vpnbook-us1-udp25000 +vpn.data username=vpnbook; nmcli connection modify vpnbook-us1-udp25000 +vpn.data password-flags=0; nmcli connection modify vpnbook-us1-udp25000 +vpn.secrets password=5m1c3f`, but replacing "5m1c3f" with the password at that link. Now, you're good to go

[Reference link](https://askubuntu.com/questions/975827/whats-a-good-free-vpn-for-ubuntu)

***

Resources:

https://documentation.ubuntu.com/server/how-to/security/install-openvpn/

https://habr.com/ru/companies/ruvds/articles/530944/