In this lab we created an Active Directory Domain Server on our Windows 2019 Server


## Installing the ADDS Role on Windows Server
- go to Server manager
- Manage -> Add Roles and Features
- check `Active Directory Domain Services` and install dependencies as well
- continue through wizard and install

### Configure our server to be the primary domain controller for our domain
- click `Promote this server to a domain controller`
- `Add a new forest` - nathan.local
- set DSRM password
- continue through wizard and install


## Domain vs. Local Administrator
Local administrators have power within the singular windows OS, while Domain administrators have power over items within the AD domain