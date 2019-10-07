ActiveReign's code execution capabilities have been modified to create an emulated shell on the target system. This shell can track the current directory to allow for easy browsing of the file system.
*Although PWD is tracked for easy browsing, the full file path is still required when referencing the file in a command*

```
root@kali:/ActiveReign# python3 test.py shell -u Administrator -p password --local-auth 192.168.56.3
[*] Shell Authentication: \Administrator (Password: p****) (Hash: False)
[*] Initiating remote connection
[+] Starting emulated shell (Host: 192.168.56.3) (User: WIN-T460\Administrator) (Method: wmiexec) (Fileless: False)
[!] This is a limited shell and requires full paths for file interactions

C:\Windows\System32> 
```

### Changing the Default Execution Method (wmiexec)
```
activereign shell -u admin01 -p password -d demo.local --exec-method smbexec srv01.demo.local
```

### Shell Actions
```
          help                                    - show this menu
          exit                                    - Close shell
        
        Navigation:
          pwd                                   - Show PWD
          dir                                   - List PWD
          cd                                    - Change directory
          
        File Interactions:
          type [remote_file]                    - Show file contents    (Full Path Required)
          download [remote_file] [location]     - Download remote file  (Full Path Required)
          upload [local_file] [location]        - Upload local file     (Full Path Required)
          delete [remote_file]                  - Delete remote file    (Full Path Required)
          
        Commands:
          [cmd]                                 - Execute remote cmd
```