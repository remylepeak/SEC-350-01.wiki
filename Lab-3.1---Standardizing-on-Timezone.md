****Commands to write and forward log server messages on Linux****

logger -t test "message here"

sudo cat /var/log/syslog | grep whattimeisit

Uncomment the ActionFileDefaultTemplate RSYSLOG_TRADTIONALFileFormat to view the timezone

****Commands to write and forward log server messages on Centos7****

sudo nano /etc/rsyslog.conf

sudo systemctl restart rsyslog

logger -t test whattimeisit2

sudo cat /var/log/messages | grep whattimeisit2

****Graylog Commands****

cat /etc/rsyslog.d/sec350.conf

echo $(date)

logger -t datecheck msg: $(date)

sudo cat /var/log/messages | grep datecheck