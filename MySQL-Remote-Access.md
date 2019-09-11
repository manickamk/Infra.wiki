iptables -A INPUT -p tcp -s 0/0 --sport 1024:65535 -d 192.168.50.111 --dport 3306 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p tcp -s 192.168.50.111 --sport 3306 -d 0/0 --dport 1024:65535 -m state --state ESTABLISHED -j ACCEPT


GRANT ALL PRIVILEGES ON *.* TO 'sathya'@'%' IDENTIFIED BY '########';

GRANT ALL ON jiradb.* TO 'sathiya'@'192.168.50.%' IDENTIFIED BY '########';


CREATE USER 'sathiya'@'localhost' IDENTIFIED BY '#######';


GRANT ALL PRIVILEGES ON *.* TO 'sathiya'@'192.168.50.%' IDENTIFIED BY '#######'  
