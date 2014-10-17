## Prerequisites

It's required to have installed the Webino Development Kit, globally.

- To install development toolkit, run `sudo npm install webino-devkit -g`

[Learn more about webino-devkit installation](How-to-install-webino-devkit)

## Module setup 

Setting up the development environment for a module.

### Automatic

1. Run `webino mod -name WebinoExample`, replace "WebinoExample" with required module name.

### Semi-automatic

1. Run `cd /var/www/public/webino/modules` to go into modules directory
- Clone required module repository and go to its directory
- Run `webino init`

## Building

1. Go to module directory
- Run `webino build` to build the module

## Testing

1. Go to module directory
- Run `webino show` to check module integration with the skeleton application 
- Run `webino phpunit` to run PHPUnit tests
- Run `webino test` to run tests and analysis
- Run `webino selenium_test` to run integration tests
  - *OPTIONAL: To specify the testing URI set the uri option, e.g. `grunt selenium_test -uri http://example.com/`*
  - *NOTE: Selenium server will be started/stopped automatically, assuming `/etc/init.d/selenium` is available to run.*

## More informations

Installation of a toolkit will:

- add the `webino` CLI command
- install PHP composer dependencies
- create Webino development workspace directories

### Requirements

- [PHP 5.5](http://php.net/)
- [PSR-2 coding style](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)
- [Linux](http://www.ubuntu.com/download)
- [Selenium](http://www.seleniumhq.org/)
- [NetBeans](https://netbeans.org/downloads/) (recommended)
- [Web browser](https://www.google.com/intl/sk/chrome/browser/) (recommended)
- [MySQL](http://www.mysql.com/)
- [Apache](http://www.apache.org/) (recommended)
- `/var/www/public/` as a localhost web server root directory, by default

### Directory structure

TODO

```
  ._api/
  ._log/
  ._test/
    ZendSkeletonApplication/
  bin/
    definition_generator.php
  config/
    module.config.php
  data/
    di/
      definition.php
  inc/
    functions.php
  nbproject/
    project.properties
    project.xml
  src/
    WebinoExample/
      Module.php
  tests/
    functional/
      AppTest.php
    resources/
      config/
        application.config.php
        module.config.php
      src/
        Application/
            Controller/
              IndexController.php
      view/
        application/
          index/
            layout.html
      init_autoloader.php
    selenium/
      WebinoExample/
        HomeTest.php
      bootstrap.php
      phpunit.xml
    WebinoExample/
    bootstrap.php
    phpunit.xml
  vendor/
  .gitignore
  composer.json
  Gruntfile.js
  LICENSE
  Module.php
  package.json
  phpdoc.xml
  pre-commit
  README
```
*NOTE: Replace "WebinoExample" with your namespace*
