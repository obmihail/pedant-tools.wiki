# [Ubuntu]

## install pip,git
> sudo apt-get install python-pip python-dev build-essential git

## clone this rep
> mkdir ~/pedant-tool && git clone git@github.com:obmihail/pedant-tool.git ~/pedant-tool/

## install selenium for python
> pip install --install-option="--install-purelib=~/pedant-tool/lib/python" -U selenium

## download phantomjs
> mkdir ~/pedant-tool/browsers

Download last version phantomjs for your system from http://phantomjs.org/download.html and extract archieve in ~/pedant-tool/browsers folder. At moment last version is 1.9.7

Don't forget make it executable:
> chmod +x ~/pedant-tool/phantomjs-*/bin/phantomjs

Now let's add alias for phantomjs in your ~/.bashrc

> echo "alias phantomjs='~/pedant-tool/phantomjs-**1.9.7-linux-x86_64**/bin/phantomjs --webdriver=4445'" >> ~/.bashrc 

reload rashrc

> source ~/.bashrc

try run phantomjs

> phantomjs

you should see message:

> PhantomJS is launching GhostDriver...

> [INFO  - blabla] GhostDriver - Main - running on port 4445

## create another aliases for short commands:
pedant
> echo "alias pedant='python ~/pedant-tool/bin/pedant'" >> ~/.bashrc

pedant-server
> echo "alias pedant-server='python ~/pedant-tool/bin/pedant-server.py'" >> ~/.bashrc

## reload bashrc
> source ~/.bashrc

## try run
> pedant-server

you should see in your terminal:

> Bottle v0.13-dev server starting up (using WSGIRefServer())...

> Listening on http://localhost:8081/

> Hit Ctrl-C to quit.

stop server and run:

> cd ~/pedant-tool/ && pedant

you should see message:

> Pedant not found items for checking in current folder

Wonderfull! Now you can use pedant! Look [[how-use-it]] for more info

# [ Windows ]

1. Install git: [manual](http://msysgit.github.com/), don't forget create rsa key and add to your github profile
2. install python 2.7 and pip http://docs.python-guide.org/en/latest/starting/install/win/ (pedant need only python and pip)
After install, set path:
> setx path "%path%;C:\Python27\;C:\Python27\Scripts\"

3. open command line
4. Use git gui and clone this rep in **c:\pedant-tool\** folder
5. Install selenium package:
> pip install --install-option="--install-purelib=C:\pedant-tool\lib\python" -U selenium
6. try run 