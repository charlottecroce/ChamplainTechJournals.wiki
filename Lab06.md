
## joining fs01-nathan to domain
- `sconfig` - server configuration
- edit default configs to match the screenshots below

![image](https://github.com/nathancroce/TechJournalsSYS-255/assets/90940521/427cb3c7-be4e-4476-b5ec-3be0fa8e5557)
![image](https://github.com/nathancroce/TechJournalsSYS-255/assets/90940521/e883de4b-b135-4397-b879-547eff903860)
- join domain nathan.local using nathan.croce-adm user

## Allowing ad02 remote access to fs01
- on ad02 - server manager - manage - add roles and features
- skip to features section
- check remote server administration tools / role administration tools / file services tools / file server resource manager tools
- install
- add fs01 to all servers

## Use RSAT to add to FS01 and create a Sales Users share
- on ad02 - all servers - rc fs01 - add roles and features
- skip to server roles
- file and storage services / file and iSCSI services / check file server & file server resource manager
- install
- Run the following Net Shell command on fs01 to open the firewall for managing the File Server
`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

- on ad02 - server manager - file and storage services - servers - rc fs01 - file server resource manager
- on ad02 - server manager - file and storage services - shares - new share
- SMB quick share - located on fs01

![image](https://github.com/nathancroce/TechJournalsSYS-255/assets/90940521/0f0e8792-547e-4d09-b136-416cc68f8a48)
- skip to create

- edit permissions and give sales-users full control over share


![image](https://github.com/nathancroce/TechJournalsSYS-255/assets/90940521/e44fc017-9960-4282-9772-5926c9c34c0d)



## map network share to drive letter
- on ad02 - group policy management
- 