AR3 has the ability to spider a host and search open file shares for sensitive information. This is done through several techniques such as: keywords in filenames, sensitive file extensions, regex patterns in contents, XLSX headers/content searches, and DOCX content searches. 

*All Spider keywords and searches can be customized through the config file at: ```~/.ar3/config.json```*

#### Spider a Host and All Shares
```
activereign enum -u user01 -p Password123 -d demo.local --spider filesrv01.demo.local
```

#### Only Search Filenames and Extensions for Matches
```
activereign enum -u user01 -p Password123 -d demo.local --spider --filename --depth 7 filesrv01.demo.local
```

#### Only Search Single Share
```
activereign enum -u user01 -p Password123 -d demo.local --spider --share HR --depth 5 filesrv01.demo.local
```

#### Spider Share and Set Starting Path
```
activereign enum -u user01 -p Password123 -d demo.local --spider --share C$ --path '/Users/JSmith/' ThinkPad-T480.demo.local
```