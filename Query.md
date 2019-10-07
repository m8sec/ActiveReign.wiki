ActiveReign can be used to perform LDAP queries on a domain and help map the environment. This is especially helpful as the results will pre-populate the database and advance the ```enum``` and ```spray``` operations, in addition to providing the tester a level of situation awareness. 

Below is a full list of query command line arguments and example applications:
```
  --users                  Query domain users
  --groups                 Query domain groups
  --computers              Query domain computers
  --domain                 Query domain information
  --trust                  Enumerate domain trust relationships
  --reversible-encryption  Lookup users with reversible encryption
  --pass-never-expire      Lookup users whos password never expires
  --pass-not-required      Lookup users with password not required
  --recon                  Perform recon on the domain and populates the AR3 database for enumeration
  --custom CUSTOM          Perform custom query
```
*If no ```--ldap-srv``` is provided, a DNS lookup will be performed on the domain name*

### Domain Information
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --domain
``` 

### List All Active Users
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --users
```

### Lookup Single User
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --users -q administrator
``` 

### List all Computers
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --computers
``` 

### Groups
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --groups
``` 

### List Group Members
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --groups -q "Domain Admins"
``` 

### List ALL Groups and Members
```
activereign query -u user01 -p Password123 -d demo.local --ldap-srv dc01.demo.local --groups -q "{all}"
``` 
