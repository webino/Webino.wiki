Webino Development Kit uses Grunt task runner for development automation.

## Features

- The `webino` command line tool
- Easy module development setup
- Building, testing and analyzing modules
- [TODO] Easy application development setup
- [TODO] Generating and publishing modules, applications
- [TODO] Building and testing aplications

## Requirements

- [PHP 5.5](http://php.net/)
- [PSR-2 coding style](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)
- [Linux](http://www.ubuntu.com/download)
- [NPM](https://npmjs.org/)
- [Node.js](http://nodejs.org/)
- [Grunt](http://gruntjs.com/)
- [Selenium](http://www.seleniumhq.org/)
- [HtmlUnit](http://htmlunit.sourceforge.net/)
- [NetBeans](https://netbeans.org/downloads/) (recommended)
- [Web browser](https://www.google.com/intl/sk/chrome/browser/) (recommended)
- [MySQL](http://www.mysql.com/)
- [Apache](http://www.apache.org/) (recommended)
- `/var/www/public/` as a localhost web server root directory, by default

## Prerequisites

It's required to have installed the Webino Development Kit, globally.

- To install development toolkit, run `sudo npm install webino-devkit -g`

Installation of a toolkit will:

- add the `webino` CLI command
- create Webino development workspace directories

### Configure toolkit

Edit `~/.webino.json` configuration.

## Module setup 

Setting up the development environment for a module.

### Automatic

1. Run `webino mod -name WebinoExample`, replace 'WebinoExample' with required module name.

### Manual

1. Run `cd /var/www/public/webino/modules` to go into modules directory
- Clone required module repository and go to its directory
- Run `webino init`

## Building

1. Go to module directory
- Run `webino build` to build the module

## Testing

1. Go to module directory

- Run `grunt show` to check module integration with the skeleton application 
- Run `webino phpunit` to run PHPUnit tests
- Run `webino test` to run test and analyze
- Run `webino selenium_test` to run integration tests
  - *OPTIONAL: To specify the testing URI set the uri option, e.g. `grunt selenium_test -uri http://example.com/`*
  - *NOTE: Selenium server will be started/stopped automatically, assuming `/etc/init.d/selenium` is available to run.*

## More informations

### Workspace directories

Webino development workspace directories:

    /var/www/public/webino/
        modules/
            WebinoExample/
        sites/
            example.tld/

