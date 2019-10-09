Using the enum operation, users can execute code on a remote host using a number of techniques found in the [Impacket](https://github.com/SecureAuthCorp/impacket) library. Currently, the following code execution methods are supported:
```
wmiexec (Default)
smbexec
atexec
winrm   (Not for module execution)
ssh     (Will use SSH for enumeration and code execution, no SMB)
```

AR3 is able to further enhance these techniques by changing where the supporting files and command output is placed. This can come in handy depending on the system/VM AR3 is run from, or position on network:

### Remote (Default)
All files are written and stored in the target system's ```\Windows\Temp``` directory. These files are deleted once execution is complete:
```
activereign enum -u administrator -p Password123 --local-auth -x ipconfig 10.0.0.2
```

### Fileless
AR3 will spin up its own SMB server to store temporary files and output: 
```
activereign enum -u administrator -p Password123 --local-auth -x ipconfig --fileless 10.0.0.2
```

### Don't know?
Use the ```test_execution``` module to find out which execution method and technique are best to use depending network position and host configuration:
```
activereign enum -u administrator -p Password123 --local-auth -M test_execution 10.0.0.2
```

### Take Over Unused Network Share
Use network location to store temp files
```
activereign -D enum -u Administrator -p Password123 --local-auth -x whoami --exec-ip 10.0.0.3 --exec-share TMP$ --exec-path "\\folder\\" 10.0.0.2
```

### Send Output to Slack
Add your Slack API key to the config.json file and add ```--slack``` to the command line arguments. This will send a copy of the command output to Slack.
```
activereign enum -u administrator -p Password123 --local-auth -x whoami --slack 10.0.0.2
```
