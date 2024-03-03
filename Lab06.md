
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
- 