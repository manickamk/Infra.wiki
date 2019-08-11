# sample configuration for iptables service
# you can edit this manually or use system-config-firewall
# please do not ask us to add additional ports/services to this default configuration
*filter
* `:INPUT ACCEPT [0:0]`
* `:FORWARD ACCEPT [0:0]`
* `:OUTPUT ACCEPT [0:0]`
* `-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT`
* `-A INPUT -p icmp -j ACCEPT`
* `-A INPUT -i lo -j ACCEPT`
* `-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT`
# enable zimbra ports
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 25 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 110 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 143 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 389 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 443 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 465 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 993 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 995 -j ACCEPT`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 7071 -j ACCEPT -s 10.10.3.0/24`
* `-A INPUT -m state --state NEW -m tcp -p tcp --dport 7071 -j ACCEPT`
######################################
* `-A INPUT -j REJECT --reject-with icmp-host-prohibited`
* `-A FORWARD -j REJECT --reject-with icmp-host-prohibited`
* `COMMIT`
