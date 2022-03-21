Always make sure to commit and save everything!

To set hotsname: set system host-name fw1-remy

To delete DHCP interface: delete interfaces ethernet 'eth0' address 'dhcp'

To set interfaces: set interfaces ethernet 'eth0' address '10.0.17.122/24'

To set interface description: set interfaces ethernet 'eth0' description 'SEC350-WAN'

To add a port: sudo firewall-cmd --add-port=80/tcp --permanent

To reload the firewall: sudo firewall-cmd --reload


Other commands for NAT and DNS:

set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

set nat source rule 15 description 'NAT FROM LAN TO WAN'

set nat source rule 15 outbound-interface 'eth0'

set nat source rule 15 source address '172.16.150.0/24'

set nat source rule 15 translation address 'masquerade'

set protocols rip eth0

set protocols rip network '172.16.150.0/29'

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set zone-policy zone DMZ from LAN firewall name 'LAN-TO-LAN'


Commands to set gateway/DNS

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system name-server 10.0.17.2

