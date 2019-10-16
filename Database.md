ActiveReign will create a new database for each [workspace](https://github.com/m8r0wn/ActiveReign/wiki/Logging) to ensure separation of the data. This is especially helpful when using the tool against multiple client environments. ```ar3.db``` is an SQLite file that keeps track of Hosts, Users, Groups, and Domain information to recall at a later time, and/or incorporate into scanning activities.

The database is powerful feature of AR3 that can be use to maintain a record of group memberships, user access, and more! Additionally, a new ```--recon``` feature has been added to the ```query``` operation, which can perform full reconnaissance on the domain using LDAP and populate the database before any enumeration activity takes place.

### Inserting/Updating Credentials
AR3 has the ability to extract credentials from the database and incorporate them into scanning actiivties. This is especially helpful when using ```--ldap``` in the command line argument. Add a new domain user through the following command:
```
activereign db -u user01 -p Password123 -d demo.local
```

### Inserting/Updating Domain Thresholds
This value is used for password spraying, lockout trackers, and more during the enumeration process. If not value is provided it will fall back to a default value of 3. Therefore, it can sometimes be helpful to manually set this value.
```
activereign db -d demo.local -t 5
```

### View Data
```
activereign db {domain|hosts|users|groups}
```

### Query Specific User Information
This information includes the number of systems the user has administrator access to:
```
activereign db users -id #
```

### Need More Help?
```
activereign db help
```

### How About Drop Into an AR3DB Shell?
```
activereign db shell
```
OR
```
ar3db
```

