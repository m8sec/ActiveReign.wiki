ActiveReign uses [IPParser](https://github.com/m8r0wn/ipparser) behind the scenes to process target inputs via the command line. Therefore, the following inputs are accepted:
* Single IP (192.168.1.10)
* IP ranges (192.168.1.1-55)
* Multiple IP's (192.168.1.3,192.168.1.7,m8r0wn.com)
* CIDR Ranges /8-/32 (192.168.1.0/24)
* DNS Names (m8r0wn.com)
* TXT files (targets.txt)

AR3 can also perform LDAP queries on the domain to automatically import target systems:
```
activereign enum -u jdoe -p Password2019 -d demo.local --ldap-srv dc01.demo.local --ldap
```
```
activereign enum -u jdoe -p Password2019 --local-auth -id 1 --ldap-srv dc01.demo.local --ldap
```
*If no ```--ldap-srv``` is provided, a DNS lookup will be performed on the domain name*

