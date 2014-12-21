## [Error 1314] Sorry. Symlink not created. You can find solution in project wiki on github.
after click Find projects button

For permanent solution use this manuals:
* [technet.microsoft.com](http://technet.microsoft.com/en-us/library/dn221947(v=ws.10).aspx)

For fast solution you can try it:
* run pedant-server.bat as administrator
* click find projects button
* if your project is created - stop server
* run pedant-server as usual (from your regular user)


## My reports is empty

* check launch log for errors or console output if you using pedant-screens utility
* check browsers in your project config, maybe you enter wrong wd_url ( webdriver url )
* check permissions for data_storage folder( Pedant need write files into web/data_storage )

##  [ERROR] Can not connect to browser: ...

This error occurs if pedant can not create connection for selenium-server. Check your wd_url parameter and selenium-server status on your wd host - [example url]( http://localhost:4444/status )

## I do not know how to write config

You can create projects from web interface or use test_project/pedant.json config for example