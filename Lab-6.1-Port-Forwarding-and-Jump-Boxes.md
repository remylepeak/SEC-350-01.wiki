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

