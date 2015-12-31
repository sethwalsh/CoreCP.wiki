Installer
- read in URL
- read in Security Policy Key
- Yes/No disable apersona auth locally
- Yes/No disable RDP auth credential popping up remotely (NLA I beleive?)
- Copy CPP.DLL to System32
- Merge CPP registry file
- unmerge all registry keys
- Install VC++ Redistributable 64 bit / 32 bit
- graphics


CPP
- Yes/No disable apersona locally
- Filter other CP's
- Read in registry settings
- - sec policy key
- - mac address + cpu + salt HASH
- - URL
- Read in LDAP attributes
- - email
- - full name
- - phone number
- Build HTTP POST string
- POST 
- Read response


Uninstall
- Remove folders
- Unmerge registry files for CPP
- Delete CPP from System32 folder
- Delete apersona folders and files
