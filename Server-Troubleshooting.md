# Unban user that triggered fail2ban

## Check IPs in jail: 
     sudo iptables -n -L


## Remove an IP from jail
     sudo fail2ban-client set sshd unbanip {ip}
