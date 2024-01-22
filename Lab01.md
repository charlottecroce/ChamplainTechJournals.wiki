In this lab, we set up our Windows workstation and PfSense firewall on vSphere. 

---

## PfSense Options Used
1. Assign Interfaces - Used for when you need to configure which network adapters are for the WAN and which are for the LAN
2. Set Interfaces IP Addresses - Used to set IP addresses of network adapters + upstream gateways
8. Shell - Opens a shell

### How to Add a Network Adapter in VSphere:
- Power off the machine
- VM Hardware Section -> Edit
- Add New Device -> Network Adapter

### How to Rename a Windows Computer
- In File Explorer, right-click on “This PC”
- “Properties” -> “Change Settings”
- Click “Change” next to “To rename this computer…”

### How to add a user on Windows
- Computer Management -> Local Users and Groups -> Users
- Right Click -> New User

### How to Add a User to a Group on Windows
- Go to user Properties -> Member Of -> Add
- Type the group name i.e. WKS01-NATHAN\Adminstrators
- Check names, if the text entered is a valid group, the text should underline

### How to Change IP Address on Windows
- Go to Network and Internet settings -> Change adapter options
- Right-click on network adapter - “properties”
- Double-click IPv4 setting
