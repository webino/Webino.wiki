## Required development tools

Before you can continue further with Webino™, you have to setup some development tools on your machine.

**Required software**

- [Linux](http://www.ubuntu.com/download) (Ubuntu / Debian recommended)
- [Apache](http://www.apache.org/) Web Server (recommended)
- [MySQL](http://www.mysql.com/) database
- [PHP 5.5](http://php.net/) with [Xdebug](http://xdebug.org/)
- [Selenium](http://www.seleniumhq.org/) Server
- [NetBeans](https://netbeans.org/downloads/) IDE (recommended)

## Operating System installation

1. Download [Ubuntu LTS](http://www.ubuntu.com/download/desktop) (14.04) and make bootable USB with [Startup Disk Creator](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-ubuntu), then install it on a target machine.
- Click `System Settings -> Details -> Install Updates`
- Fix locale & install required packages. <br />
```
sudo locale-gen en_US.UTF-8 && locale-gen sk_SK.UTF-8 && dpkg-reconfigure locales && update-locale && \
apt-get update && apt-key update && \
apt-get install -y build-essential libpcre3-dev libssl-dev libwww-perl autoconf
```

### Install OS utilities

Optionally you can install some useful utilities on your Linux operating system.

#### System Load Indicator
```
sudo apt-get install -y indicator-multiload && indicator-multiload &
```

## Development tools installation

Install [npm](https://www.npmjs.org/) and [Grunt CLI](https://github.com/gruntjs/grunt-cli), **SSHFS**, [Git](http://git-scm.com/), [git-flow](https://github.com/nvie/gitflow), [Graphviz](http://www.graphviz.org/) ...

```
sudo apt-get install -y nautilus-open-terminal npm nodejs-legacy sshfs git git-flow graphviz && \
sudo npm install -g grunt-cli
```

### NetBeans IDE with [JDK7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)

```
cd ~/Downloads && \
wget http://download.netbeans.org/netbeans/8.0/final/bundles/netbeans-8.0-php-linux.sh -O netbeans-php-linux.sh && \
chmod +x netbeans-php-linux.sh && \
apt-get install -y openjdk-7-jdk && \
./netbeans-php-linux.sh
```
*NOTE: You should change the version to download the latest NetBeans.*

After NetBeans installation, **Install/Reload in Development IDE** the Webino4NetBeans plugin.

```
cd ~/Downloads && \
git clone https://github.com/webino/Webino4NetBeans.git && \
netbeans Webino4NetBeans
```

Install editor protocol handler, the **open source by click from web-browser** feature:

```
echo 'Installing one-click file open from web browser debugger...' && \
sudo touch /usr/share/applications/editor.desktop && \
echo '[Desktop Entry]
Name=Editor Handler
Exec=/usr/local/bin/run-netbeans.sh %u
Type=Application
Terminal=false
Categories=System;
MimeType=x-scheme-handler/editor;
Comment=Editor handler
' | sudo tee /usr/share/applications/editor.desktop && \
sudo touch /usr/local/bin/run-netbeans.sh && \
echo '#!/bin/bash
url="$1"
REWRITE=( $(FIS=" " echo "$(echo $url | sed -s '"'s/%2F/\//g'"' | sed -s '"'s/.*file=\(\/.*\)\&line=\(.*\)/\1\ \2/'"')") );
line=${REWRITE[1]}
file=${REWRITE[0]}
# Netbeans
netbeans "$file:$line"
' | sudo tee /usr/local/bin/run-netbeans.sh && \
sudo chmod +x /usr/local/bin/run-netbeans.sh && \
sudo gconftool-2 -s /desktop/gnome/url-handlers/editor/command --type String '/usr/local/bin/run-netbeans.sh %s' && \
sudo gconftool-2 -s /desktop/gnome/url-handlers/editor/enabled --type Boolean true && \
sudo update-desktop-database
```