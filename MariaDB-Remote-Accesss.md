View Access node.

`SELECT User, Host FROM mysql.user WHERE Host <> 'localhost';`

Access

`GRANT ALL PRIVILEGES ON *.* TO 'root'@'10.9.8.%' IDENTIFIED BY 'XXXX' WITH GRANT OPTION;`

Firewall 

`firewall-cmd --add-port=3306/tcp `
`firewall-cmd --permanent --add-port=3306/tcp`

Password Changes 

`SET PASSWORD FOR 'username'@'localhost' = PASSWORD('NEW PASSWD');`