All logs are stored in ```~/.ar3```, and broken down by workspace. Workspaces can be modified in the config.json file, or at run time using ```-W new_workspace```. 

```
~/.ar3
  |_certs
  |_config.json
  |_scripts
  |_Workspaces
    |_default
      |_ar3.db
      |_enum.csv
      |_spray.csv
    |_new_workspace
      |_ar3.db
      |_enum.csv
      |_spray.csv
```