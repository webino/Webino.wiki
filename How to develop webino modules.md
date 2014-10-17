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

```
Builded API documentation --------------------- ._api/
Build logs ------------------------------------ ._log/
Testing environment --------------------------- ._test/
Testing application ----------------------------- ZendSkeletonApplication/
Module CLI tools ------------------------------ bin/
Dependency injection definition generator ----- definition_generator.php
Module configuration -------------------------- config/
                                                  module.config.php
Module data assets ---------------------------- data/
Generated dependency injection definitions ----- di/
                                                    definition.php
PHP files to include -------------------------- inc/
                                                  functions.php
NetBeans SDK project properties --------------- nbproject/
                                                  project.properties
                                                  project.xml
Module PHP source ----------------------------- src/
                                                  WebinoExample/
Module main class --------------------------------- Module.php
Module tests ---------------------------------- tests/
Functional tests -------------------------------- functional/
                                                    AppTest.php
Module tests resources -------------------------- resources/
Module test configuration ------------------------- config/
Testing application configuration ------------------- application.config.php
Module test configuration --------------------------- module.config.php
Test assets PHP source --------------------------- src/
                                                      Application/
                                                          Controller/
Testing application index controller ---------------------- IndexController.php
Module test view templates ------------------------ view/
                                                      application/
                                                        index/
                                                          layout.html
Testing application autoloader -------------------- init_autoloader.php
Integration tests ------------------------------- selenium/
                                                    WebinoExample/
                                                      HomeTest.php
                                                    bootstrap.php
                                                    phpunit.xml
Unit tests -------------------------------------- WebinoExample/
                                                  bootstrap.php
                                                  phpunit.xml
Third-party libraries ----------------------- vendor/
                                                .gitignore
Package dependency configuration -------------- composer.json
Automation tool file -------------------------- Gruntfile.js
                                                LICENSE
Standard module file -------------------------- Module.php
Automation tool configuration ----------------- package.json
Documentor configuration ---------------------- phpdoc.xml
VCS pre-commit hook --------------------------- pre-commit
                                                README
```
*NOTE: Replace "WebinoExample" with your namespace*
