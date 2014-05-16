# [Ubuntu]

## install pip,git
> sudo apt-get install python-pip python-dev build-essential git

## clone this rep
> mkdir ~/pedant-tool && git clone git@github.com:obmihail/pedant-tools.git ~/pedant-tools/

## install selenium for python
> pip install --install-option="--install-purelib=~/pedant-tools/lib/python" -U selenium

## download phantomjs
> mkdir ~/pedant-tools/browsers

Download last version phantomjs for your system from http://phantomjs.org/download.html and extract archieve in ~/pedant-tools/browsers folder. At moment last version is 1.9.7

Don't forget make it executable:
> chmod +x ~/pedant-tools/phantomjs-*/bin/phantomjs

Now let's add alias for phantomjs in your ~/.bashrc

> echo "alias phantomjs='~/pedant-tools/phantomjs-**1.9.7-linux-x86_64**/bin/phantomjs --webdriver=4445'" >> ~/.bashrc 

reload rashrc

> source ~/.bashrc

try run phantomjs

> phantomjs

you should see message:

> PhantomJS is launching GhostDriver...

> [INFO  - blabla] GhostDriver - Main - running on port 4445

## create another aliases for short commands:
pedant-screens
> echo "alias pedant-screens='python ~/pedant-tools/bin/pedant-screens'" >> ~/.bashrc

pedant-crawler
> echo "alias pedant-crawler='python ~/pedant-tools/bin/pedant-crawler'" >> ~/.bashrc

pedant-server
> echo "alias pedant-server='python ~/pedant-tools/bin/pedant-server.py'" >> ~/.bashrc

## reload bashrc
> source ~/.bashrc

## try run
> pedant-server

you should see in your terminal:

> Bottle v0.13-dev server starting up (using WSGIRefServer())...

> Listening on [http://localhost:8081/](http://localhost:8081/)

> Hit Ctrl-C to quit.

stop server and run:

> cd ~/pedant-tools/ && pedant-screens

you should see message:

> Pedant not found items for checking in current folder

## Wonderfull! Now you can use pedant! Look [[how-use-it]] for more info

# [ Windows ]

Install git: [manual](http://msysgit.github.com/), don't forget create rsa key and add to your github profile

Install python 2.7 and pip http://docs.python-guide.org/en/latest/starting/install/win/ (pedant need only python and pip)
After install, set path for python and pip:

> setx path "%path%;C:\Python27\;C:\Python27\Scripts\"

Use git gui and clone this rep in **c:\pedant-tools\** folder

Install selenium package:

> pip install --install-option="--install-purelib=C:\pedant-tools\lib\python" -U selenium

Install PIL library for python 2.7 from http://www.pythonware.com/products/pil/

Download phantomjs from http://phantomjs.org/download.html in  c:\pedant-tools\browsers folder (you need create it)


Let's create aliases for fast launch:

> doskey pedant-screens=python c:\pedant-tools\bin\pedant-screens

> doskey pedant-crawler=python c:\pedant-tools\bin\pedant-crawler

> doskey pedant-server=python c:\pedant-tools\bin\pedant-server.py

> doskey phantomjs=C:\pedant-tools\browsers\phantomjs-1.9.7-windows\phantomjs.exe --webdriver=4445


And now let's try launch pedant:

> pedant-server

you should see next output:

> Bottle v0.13-dev server starting up (using WSGIRefServer())...

> Listening on http://localhost:8081/

> Hit Ctrl-C to quit.

Stop server (ctrl+c) and type:

> pedant-screens

you should see next output:

> Pedant not found items for checking in current folder

for checking phantomjs, type:

> phantomjs

you shold see output:

> PhantomJS is launching GhostDriver...

> [INFO  - blabla] GhostDriver - Main - running on port 4445

## Yea! We do this! Pedant installed


# Test launch: [ANY OS]

type in your command-line\terminal:

> pedant-server

open in your browser: [http://localhost:8081/](http://localhost:8081/)

you should see pedant web interface