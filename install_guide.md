# [For fast start]
If you do not know about python, pip, git - use [portable version](https://github.com/obmihail/pedant-tools/tree/pedant-portable)

Manual:
* Download [zip](https://github.com/obmihail/pedant-tools/archive/pedant-portable.zip)
* Extract it
* In windows: Launch bin/pedant-server.bat 
* In linux: make bin/pedant-server executable (chmod +x bin/pedant-server) and run it (./bin/pedant-server)
* open [Pedant main page](http://localhost:8081) 

# [Ubuntu]

1. install pip,git
> sudo apt-get install python-pip python-dev build-essential git

2. clone this rep
> git clone git@github.com:obmihail/pedant-tools.git ~/pedant-tools/

3. run install script
> sh linux-install.sh

4. download phantomjs from http://phantomjs.org/download.html and extract archieve in ~/pedant-tools/browsers folder. At moment last version is 1.9.7.

5. Don't forget make it executable:
> chmod +x ~/pedant-tools/browsers/phantomjs-*/bin/phantomjs

6. add alias for phantomjs in your ~/.bashrc
> echo "alias phantomjs='~/pedant-tools/browsers/phantomjs-**1.9.7-linux-x86_64**/bin/phantomjs --webdriver=4445'" >> ~/.bashrc 

7. reload bashrc
> source ~/.bashrc

8. try run phantomjs
> phantomjs

    you should see message:
    > PhantomJS is launching GhostDriver...
    
    > [INFO  - blabla] GhostDriver - Main - running on port 4445

9. Now try run pedant-server
> pedant-server

    you should see in your terminal:

    > Bottle v0.13-dev server starting up (using WSGIRefServer())...
    
    > Listening on [http://localhost:8081/](http://localhost:8081/)
    
    > Hit Ctrl-C to quit.

10. stop server and run pedant-screens:
> cd ~/pedant-tools/ && pedant-screens

    you should see message:

    > Pedant not found items for checking in current folder

### Wonderfull! Now you can use pedant! Look [[how-use-it]] for more info

# [ Windows ]

1. Install git: [manual](http://msysgit.github.com/), don't forget** create rsa key** and add to your github profile

2. Install **python 2.7** and **pip** [http://docs.python-guide.org/en/latest/starting/install/win/](http://docs.python-guide.org/en/latest/starting/install/win/)

3. After install, set path for python and pip (**open command-line as administator**):
> setx path "%path%;C:\Python27\;C:\Python27\Scripts\"

4. Use git gui and clone this rep in **c:\pedant-tools\** folder

5. Use **pip** and install selenium package:
> pip install --install-option="--install-purelib=**C:\pedant-tools**\lib\python" -U selenium

6. Install PIL library for python 2.7 from here: [http://www.pythonware.com/products/pil/](http://www.pythonware.com/products/pil/)

7. Download phantomjs from here: [http://phantomjs.org/download.html](http://phantomjs.org/download.html) in  c:\pedant-tools\browsers folder (you need create it)

8. Let's create aliases for fast launch (**run command-line as administrator**):
    
    > doskey pedant-screens=python c:\pedant-tools\bin\pedant-screens
    
    > doskey pedant-crawler=python c:\pedant-tools\bin\pedant-crawler
    
    > doskey pedant-server=python c:\pedant-tools\bin\pedant-server
    
    > doskey phantomjs=C:\pedant-tools\browsers\phantomjs-1.9.7-windows\phantomjs.exe --webdriver=4445

9. And now let's try launch pedant (run commad line as your user):
> pedant-server

    you should see next output:

    > Bottle v0.13-dev server starting up (using WSGIRefServer())...
    
    > Listening on http://localhost:8081/

    > Hit Ctrl-C to quit.

10. Stop server (ctrl+c) and run pedant-screens:
> pedant-screens

    you should see next output:

    > Pedant not found items for checking in current folder

11. for launch phantomjs, type:
> phantomjs

    you should see output:

    > PhantomJS is launching GhostDriver...

    > [INFO  - blabla] GhostDriver - Main - running on port 4445

## Yea! We do this! Pedant installed