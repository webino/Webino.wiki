#### [[HOME]] / How to install / Webino devkit installation

Webino Development Kit (webino-devkit) is an automation tool to accelerate the development of web applications based on Zend Framework 2.

## Features

- The `webino` command line tool
- Uses Grunt task runner
- Easy module development setup
- Building, testing and analyzing modules
- [TODO] Easy application development setup
- [TODO] Generating and publishing modules, applications
- [TODO] Building and testing aplications

## Installation

It's required to install the Webino Development Kit globally.

- To install development toolkit, run: <br />
`sudo npm install webino-devkit -g --unsafe-perm`

## Configuration

Edit `~/.webino.json` configuration.

TODO configuration description

## Usage

Webino Development Kit is used as a `webino` command line tool.

[Learn more about webino devkit usage](How-to-use-webino-devkit)

## Requirements

- [PHP 5.5](http://php.net/)
- [Linux](http://www.ubuntu.com/download)
- [NPM](https://npmjs.org/)
- [Node.js](http://nodejs.org/)
- [Grunt](http://gruntjs.com/)
- [Selenium](http://www.seleniumhq.org/)
- [HtmlUnit](http://htmlunit.sourceforge.net/)
- [Web browser](https://www.google.com/intl/sk/chrome/browser/) (recommended)
- `/var/www/public/` as a localhost web server root directory, by default

## More informations

Installation of a toolkit will:

- add the `webino` CLI command
- install PHP composer dependencies
- create Webino development workspace directories

### Workspace directories

Webino development workspace directories:

```
/var/www/public/webino/
  modules/
    WebinoExample/
      sites/
        example.tld/
```