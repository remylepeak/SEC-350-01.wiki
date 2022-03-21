Port Forwarding

configure

show nat source

set nat destination rule 10 description "HTTP->WEB01"

set nat destination rule 10 destination port 80

set nat destination rule 10 inbound-interface eth0

set nat destination rule 10 protocol tcp

set nat destination rule 10 translation address 172.16.50.3

set nat destination rule 10 translation port 80

commit

save


Commands to configure jump box, in case you need a refresher...

ls /etc/netplan

sudo cat /etc/netplan/00-installer-config.yaml

sudo nano /etc/netplan/00-installer-config.yaml

  change text inside nano to...

  network:

    version: 2

    renderer: networkd

    ethernets:

       ens160:

          dhcp4: false

          addresses: [172.16.50.4/29]

          gateway4: 172.16.50.2

          nameservers: 

            addresses: [172.16.200.11]

^x, y

sudo netplan apply

sudo passwd champuser

ip a


Other firewall commands:

configure

show firewall name MGMT-TO-LAN 

show firewall name LAN-to-DMZ 

set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.1-172.16.50.6

commit

save

set firewall name LAN-to-DMZ rule 30 action accept

set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.1-172.16.50.6

set firewall name LAN-to-DMZ rule 30 port 22

set firewall name LAN-to-DMZ rule 30 protocol tcp

set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11

commit

save


configure

show nat

set nat destination rule 30 description "Port Forward: ssh to jump"

set nat destination rule 30 destination port 22

set nat destination rule 30 inbound-interface eth0

set nat destination rule 30 protocol tcp

set nat destination rule 30 translation address 172.16.50.4

set nat destination rule 30 translation port 22

commit

save

configure

show firewall name WAN-to-DMZ

set firewall name WAN-to-DMZ rule 30 action accept

set firewall name WAN-to-DMZ rule 30 description "Allow WAN to ssh to jump"

set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4

set firewall name WAN-to-DMZ rule 30 destination port 22

set firewall name WAN-to-DMZ rule 30 protocol tcp

commit

save


****Reflection****:

