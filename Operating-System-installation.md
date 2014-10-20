#### [[HOME]] / [[Workstation prerequisites]] / Operating System installation

We'll install Ubuntu, the Linux operating system.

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

It displays CPU, memory, network, and other useful data in the OS toolbar.

```
sudo apt-get install -y indicator-multiload && indicator-multiload &
```