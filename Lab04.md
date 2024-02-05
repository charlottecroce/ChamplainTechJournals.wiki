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

