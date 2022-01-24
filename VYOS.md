****Always make sure to commit and save everything!****


To set hotsname: set systemctl host-name fw1-remy

To delete DHCP interface: delete interfaces ethernet 'eth0' address 'dhcp'

To set interfaces: set interfaces ethernet 'eth0' address '10.0.17.122/24'

To set interface description: set interfaces ethernet 'eth0' description 'SEC350-WAN'

To add a port: sudo firewall-cmd --add-port=80/tcp --permanent

To reload the firewall: sudo firewall-cmd --reload


Other commands:

