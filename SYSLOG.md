yum -y install rsyslog

Systemctl start rsyslog

Systemctl stop rsyslog

Systemctl restart rsyslog


Sudo nano /etc/rsyslog.conf, then make sure to uncomment the 4 # in total

#Provides UDP syslog reception

#$ModLoad imudp

#$UDPServerRun 514

#Provides TCP syslog reception

#$ModLoad imtcp

#$InputTCPServerRun 514


The
