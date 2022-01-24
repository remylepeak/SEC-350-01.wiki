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


The command to check to see if rsyslog is listening

netstat -tupan | grep '514'


If you want to tail a message, use logger -t test 'YOURMESSAGEHERE'
