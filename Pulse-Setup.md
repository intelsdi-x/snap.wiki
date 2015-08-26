# General Setup
Note: This page is a WIP.

Learning Go: http://tour.golang.org/welcome/1  
Git: http://rogerdudler.github.io/git-guide/

###Installing Go
If you're using Windows, create a Linux VM. (E.g. in Virtual Box: https://www.virtualbox.org/wiki/Downloads)

Instructions on installing the latest version of go via GVM (Go Version Manager)
http://www.hostingadvice.com/how-to/install-golang-on-ubuntu/

Installing Go if you don’t want to use GVM (make sure it is **go1.5**): https://golang.org/doc/install

###Create directories
```
mkdir $HOME/go
export GOPATH=$HOME/go
mkdir -p $GOPATH/src/github.com/intelsdi-x/
cd $GOPATH/src/github.com/intelsdi-x/
```

Fork the pulse github to the above path (click fork in github, `git clone` the url)

###Export and path variables
Add these lines to your ~/.bashrc

If you installed go via gvm make sure that any gvm-related entries in your .bashrc (such as a `gvm use` statement to set the active go version) come BEFORE the following:
```
#go/pulse
export GOPATH=$HOME/go
export PULSE_PATH=$GOPATH/src/github.com/intelsdi-x/pulse/build 
export PATH=$PATH:$GOPATH/bin:$PULSE_PATH/bin
```

If you need to work around the proxy settings also add these:
```
#proxy settings
export HTTP_PROXY=http://proxy-us.intel.com:911/
export HTTPS_PROXY=http://proxy-us.intel.com:911/
export FTP_PROXY=http://proxy-us.intel.com:911/
export NO_PROXY="intel.com,192.168.0.0/16,10.0.0.0/8,127.0.0.1"
export http_proxy=http://proxy-us.intel.com:911/
export https_proxy=http://proxy-us.intel.com:911/
export ftp_proxy=http://proxy-us.intel.com:911/
export no_proxy="intel.com,192.168.0.0/16,10.0.0.0/8,127.0.0.1"
```

And then run `source ~/.bashrc`

If you're having problems with GOROOT try running the following:
`unset GOROOT`

If there are still proxy issues run:
`git config --global http.proxy http://proxy-us.intel.com:911`

##Other tools you need 
If on OSX, install brew and use `brew` instead of `apt-get`:   
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
```
go get github.com/tools/godep
sudo apt-get install mercurial
sudo apt-get -y install facter
sudo apt-get install python-psutil python3-psutil 
go get golang.org/x/tools/cmd/goimports
```
If you get the error "unrecognized import path" go to: 
http://stackoverflow.com/questions/20458796/unrecognized-import-path-with-go-get

## Compiling and running pulse
```
cd pulse
make
```

If you see error messages such as ‘godep: command not found’ after running `make` add this to the .bashrc:
```
export GOBIN=$GOPATH/bin
export PATH=$PATH:$GOBIN
```

## Updating code with commits on master
```
git remote add upstream https://github.com/intelsdi-x/pulse.git(only do this once)
git pull --rebase upstream master
```

## Testing 	
`./scripts/test.sh`

If you get an error like:
```
Expected: 'dial tcp: unknown port tcp/-1'
Actual:   'dial tcp: lookup tcp/-1: nodename nor servname provided, or not known'
(Should be equal)
```
The current work around is:
`export GODEBUG=netdns=go`

If you want to use Sublime text editor:  
Add package control (https://packagecontrol.io/installation)  
In package control, add GoSublime and Godef (to jump to function definitions)

## Plugins
https://github.com/intelsdi-x/pulse/blob/master/cmd/pulsectl/README.md

`rm $PULSE_PATH/plugin/pulse-collector-pcm` (pcm currently doesn’t work)

Loading a plugin and task:
In one terminal:
`pulsed -l 1` (this is log level 1 so it’s showing even debug messages) 

In another terminal:
```
pulsectl plugin load build/plugin/pulse-collector-psutil
pulsectl plugin load build/plugin/pulse-processor-passthru
pulsectl plugin load build/plugin/pulse-publisher-file
pulsectl metric list
pulsectl plugin list
pulsectl task create -t cmd/pulsectl/sample/psutil-file.json 
pulsectl task list
pulsectl task export 1
pulsectl task watch 1
```
You can look at this in the browser:
```
localhost:8181/v1/tasks/<taskID>
localhost:8181/v1/tasks/<taskID>/watch
```

To load all plugins at once do ctrl-c on your pulsed run and do this instead:   
`pulsed -l 1 -a $PULSE_PATH/plugin`