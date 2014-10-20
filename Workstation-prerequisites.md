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
