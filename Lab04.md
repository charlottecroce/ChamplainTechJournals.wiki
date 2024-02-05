this week we configured dhcp01-nathan to run the dhcp server. now wks01 uses dhcp rather than static IP assignment

## dhcp configuration
- connect to dhcp01-nathan via puTTY
- `sudo yum install dhcp`
- configure `/etc/dhcp/dhcpd.conf` file
- start&enable dhcp
- configure dhcp on firewall
- configure wks01-nathan to use DHCP instead of static IP

### to start dhcp
`systemctl start dhcpd`

### to check status of dhcp
`systemctl status dhcpd`

### configure dhcp to start on boot
`systemctl enable dhcpd`

### configure dhcp on firewall
- `firewall-cmd --add-service=dhcp --permanent`
- `firewall-cmd --reload`
- `firewall-cmd --list-all`

### search for dhcp logs from wks01-nathan
`sudo cat /var/log/messages | grep wks01-nathan`


### release dhcp
`ipconfig /release`

### renew dhcp
`ipconfig /renew`

### filtering dhcp messages in wireshark
`udp.port==67`


## disable root access via ssh
- `nano /etc/ssh/sshd_config`
- change `PermitRootLogin` from yes to no and uncomment
- `systemctl restart sshd`

