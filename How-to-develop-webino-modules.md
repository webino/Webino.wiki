Webino Development Kit uses Grunt task runner for development automation.

## Requirements

- [PSR-2 coding style](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)
- [Linux](http://www.ubuntu.com/download)
- [NPM](https://npmjs.org/)
- [NODE.JS](http://nodejs.org/)
- [Selenium](http://www.seleniumhq.org/)
- [HtmlUnit](http://htmlunit.sourceforge.net/)
- [NetBeans](https://netbeans.org/downloads/) (recommended)
- [Web browser](https://www.google.com/intl/sk/chrome/browser/) (recommended)

## Prerequisites

It is required to have installed the Webino Development Kit globally.

- To install development toolkit, run `sudo npm install webino-devkit -g`

## Setup module

Setting up the development environment of a module.

- Go to Webino modules directory and run `cd /var/www/webino/modules`

### Automatically
1. Clone this repository and go to its directory
1. Run `webino init`

### Manually
1. Clone this repository and go to its directory
2. Run `npm install`
3. Run `grunt update` to update module development environment
4. Open project in (NetBeans) IDE
5. To check module integration with the skeleton application run `grunt preview`

## Testing

1. Go to module directory
2. Run `grunt build` to build the module
2. Run `grunt phpunit` to run PHPUnit tests
4. Run `grunt test` to run test and analyze
5. Run `grunt selenium_test` to run integration tests
  - *OPTIONAL: To specify the testing URI set the uri option, e.g. `grunt selenium_test -uri http://example.com/`*
  - *NOTE: Selenium server will be started/stopped automatically, assuming `/etc/init.d/selenium` is available to run.*


