This mode is used for system/domain enumeration. Users can authenticate with a user/hash, user/password, or SMB null session. Dont want your creds stored in .bash_history? Define all fields except the password and you will be prompted at run time for the value:

See below for some example use cases:

### Basic Enumeration
```
activereign enum -u user01 -p Password123 -d demo.local 10.0.0.0/24
```

### LDAP Enumeration
Users can provide ```{ldap}``` as the target input to instruct AR3 to enumerate all hosts on the domain. If no LDAP server is provided with ```--ldap-srv```, the program will perform a DNS lookup on the domain name. Depending on position, or to reduce time, it may be helpful to provide this value; but not required.
```
activereign -u user01 -p Password123 -d demo.local {ldap}
```

Find and validate all end of life operating systems on the domain:
```
activereign -u user01 -p Password123 -d demo.local {eol}
```

### Checking for Local Administrator Credential Reuse
```
activereign -u Administrator -p SecretPassword --local-auth -id 1 --ldap-srv DC01.demo.local {ldap}
```

### Enumerate Shares & Permissions on Target Hosts
```
activereign -u user01 -p Password123 -d demo.local -s 10.0.0.0-100
```

### And More...
```
positional arguments:
  target                         target.txt, 127.0.0.0/24, range, "ldap", "eol"

optional arguments:
  -h, --help                     show this help message and exit
  -t TIMEOUT                     Connection timeout
  --gen-relay-list               Create a file of all hosts that dont require SMB signing
  --threshold LOCKOUT_THRESHOLD  Domain/System Lockout Threshold (Exits 1 attempt before lockout)

Host Authentication:
  -u USER                        Set username (Default=null)
  -H HASH, -hashes HASH
                                 Use Hash for authentication
  -p PASSWD                      Set password (Default=null)
  -id CRED_ID                    Use creds from db for ldap queries/enumeration
  -d DOMAIN                      Set domain (Default=null)
  --local-auth                   Authenticate to target host, no domain

Enumerating Options:
  --pass-pol                     Enumerate password policy
  --loggedon                     Enumerate logged on users
  --sessions                     Enumerate active sessions
  --services                     Show running services
  --services-all                 Show all services
  --tasklist                     Show running processes
  -s, --sharefinder              Find open file shares & check access

Gathering Credentials:
  --sam                          Dump local SAM db
  --ntds                         Extract NTDS.dit file
  --use-vss                      Use the VSS method insead of default DRSUAPI

WMI Query:
  --wmi WMI_QUERY                Execute WMI theory
  --wmi-namespace WMI_NAMESPACE  WMI namespace (Default: root\cimv2)

Module Execution:
  -M MODULE                      Use AR3 module
  -o MODULE_ARGS                 Provide AR3 module arguments
  -L LIST_MODULES                List all available modules

Spidering:
  --spider                       Crawl file share and look for sensitive info
  --depth MAX_DEPTH              Set scan depth (Default: 3)
  --share SHARE                  Define network share to scan: 'C$'
  --path START_PATH              Define starting path for share: '/Windows/Temp/'
  --filename                     Scan Filenames & extensions only

Command Execution:
  -x EXECUTE                     Command to execute on remote server
  -X PS_EXECUTE                  Execute command with PowerShell
  --force-ps32                   Run PowerShell command in a 32-bit process
  --obfs                         Obfuscate PowerShell scripts
  --exec-method EXEC_METHOD      Code execution method {wmiexec, smbexec}
  --exec-ip EXEC_IP              Set server used for code execution output
  --exec-share EXEC_SHARE        Set share used for code execution output
  --exec-path EXEC_PATH          Set path used for code execution output
  --fileless                     Spawn SMB server for code execution output
  --no-output                    Execute command with no output
  --slack                        Send execution output to Slack (Config required)

Scanning Options:
  --ldap-srv LDAP_SRV            Define LDAP server
```