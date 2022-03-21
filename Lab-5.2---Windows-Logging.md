Create Reverse Zones for LAN, MGMT and DMZ

Create A and PTR records for

web01 (DMZ)

fw01(lan interface)

fw-mgmt(mgmt interface)

mgmt01 (A record should already be there)

wks01(A record should already be created)

log01 (mgmt)


Delete firewall commands:

delete firewall name DMZ-to-MGMT

delete firewall name DMZ-to-WAN

delete firewall name LAN-to-DMZ

delete firewall name MGMT-to-DMZ

delete firewall name WAN-to-DMZ

delete firewall name DMZ-to-LAN

delete firewall name MGMT-to-LAN rule 10


Sidecar:

Sidecar is a windows agent that will run on mgmt. It communicates with graylog over the winlogbeat input you just created.
Reflection:


Other firewall commands:

sudo firewall-cmd --zone=public --add-port=5044/tcp --permanent

sudo firewall-cmd --reload
