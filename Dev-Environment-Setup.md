
## Common 
### Getting github access
`git clone git@github.com:jingle3276/dishesmap_web.git`

## Mac
### Install Homebrew 
### brew update
### brew install node 
### npm install -g jshint
### brew instsall phantomjs
### brew install python 
### pip install virtualenv
### pip install virtualenvwrapper
### Install Cordova CLI
#### sudo npm install -g cordova



### Setup Virtual Environment 
* Install Virtual Environment Wrapper 
  http://virtualenvwrapper.readthedocs.org/en/latest/command_ref.html
* mkvirtualenv dmwa -a [PROJECT_FULL_PATH]
* Setup DMWA_HOME environment variable
* put this line in the postactivate 
`export DMWA_HOME=/Users/yzhao/dev/workspaces/workspace_dishesmap/dishesmap_web`

## Windows (Cygwin)
* Install Cygwin: `ruby, ruby-rake, ruby-json, dos2unix, python2.7, cygserver, apache2`
* Download easy_install script: https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py
* `easy_install pip`
* Note: If pip it not working(show no output), need to install libuuid-devel and binutils from Cygwin setup
* `pip virtualenv`
* `pip virtualenvwrapper`
* Setup a new virutal env: `mkvirtualenv [-a project_path] ENVNAME`
* Follow Mac Setup Virtual Environment
* [Download](http://apache.petsads.us//httpd/binaries/win32/httpd-2.2.25-win32-x86-openssl-0.9.8y.msi) and Install Apache 2.2
(Skype binds port 80 which may cause apache failed to start. If getting such issue, close Skype) 
http://stackoverflow.com/questions/3482616/apache-installation-on-windows-7
* Install nodejs(npm): http://nodejs.org/download/
* Fix npm(in admin mode cygwin): `dos2unix /cygdrive/c/Program\ Files\ \(x86\)/nodejs/npm`
* Install jshint v2.4.4: `npm install jshint -g`
* phantomjs: http://phantomjs.org/download.html 
extract the zip and copy the phantom.exe file inside it to cygwin's bin directory (c:/cygwin/bin e.g.)
* note: on windows 7 and duo graphic system (intel and nvdia) phantomjs 1.9.1 hangs. To fix it, Go to phantomjs.exe folder, Right click on the icon of phantomjs.exe and in the submenu of run with graphic processor select change default graphics processor, In the opened program, select again the phantomjs programm from the list (or browse to it) and set the nvidia graphics processor as the default processor to run it. 
check here for details.https://github.com/ariya/phantomjs/issues/10845
* install cygserver: start cygwin as Administrator; Type in: `cygserver-config`; When it's finished, start the service:`net start cygserver` (note: once cygsever started, it will self-start when windows restarted)
refer: http://mail-archives.apache.org/mod_mbox/httpd-users/200509.mbox/%3C20050921001023.83114.qmail@web51715.mail.yahoo.com%3E
http://www.beaconhill.com/solutions/kb/cygwin/apache-cygwin-setup.html
* Install apache2 (from cygwin setup)
`/usr/sbin/apachectl2 start` (note: apache2 need the cygserver to start )
* Setup a log folder for apache: `mkdir -p /opt/wz/log/dmwa/`
* Troubleshooting: In cygwin env when starting apache, if got this error `/usr/sbin/apachectl2: line 78:  7312 Segmentation fault (core dumped) $HTTPD $ARGV` please restart cygserver `net stop cygserver ; net start cygserver` in cygwin administrator mode 
