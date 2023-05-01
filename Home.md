Attention!
------------
**This documentation has been translated into English using machine technologies. The text may contain typos, inaccuracies and semantic errors.**

About the program
------------
Open Server Panel is an advanced analog of such [WAMP](https://ru.wikipedia.org/wiki/WAMP) assemblies like Xampp, Denwer, Vertrigo, Wampserver and other similar programs. If you have previously worked with such software, then it will not be difficult for you to quickly master the Open Server Panel. 

Open Server Panel can work without installation, only preliminary preparation of the system is required. This means that you can safely transfer the program directory to any place on the disk or even copy it to another computer. The package already includes a tool for preparing Windows to work with the Open Server Panel — [System Preparation Tool](https://github.com/OSPanel/SysPrepTool).

The software package can be managed through two control panels: the web interface and the command line interface (CLI). Both control panels interact with the program via the API over the HTTP protocol, while the program itself works unnoticed by the user.

The web interface is under development, so at the moment the program management is available only in console mode, and changing the settings is possible only by manually editing the configuration files.

Testing
------------

Open Server Panel 6 is, in fact, a new software product, the source code of which was written by us from scratch without regard to old developments.

The main differences of the new version of Open Server Panel:

- Full user access to the entire configuration of modules
- Program management in console mode and via the web interface
- Full control over processes (including monitoring and recovery after a failure)
- The possibility of parallel operation of any modules (you can turn on at least all at the same time)
- Ability to create module configuration profiles (including configuration files)
- Personalization of settings for each domain (from IP to PHP version)
- Pre-configured environment for each module (up to the entry into the shell/cli with one command)
- 100% stable operation without bugs/freezes and encoding problems
- Public access to all settings/templates/languages/documentation on GitHub

For testing purposes, we suggest that you check the operation of all available Open Server Panel functions on several computers with different versions of Windows and a set of installed software, if possible. Please let us know about any inconveniences or oddities in the operation of the program, as well as about your ideas for improving/changing the functionality and interface.

System requirements
------------
| Type | Description |
| ---: | :--- |
| **Operating system** | Windows 7 SP1 x64 / Windows Server 2008 R2 SP1 or later<br>There are no versions for Linux and macOS<br>32-bit systems are not supported |
| **Free hardware resources** | from 3 GB of RAM and from 10 GB of disk space |
| **Mandatory software** | MSVC++ 2005-2022 Redistributable Packages (it is included) |
| **File system** | NTFS (network drives are not supported) |

You may need to limit the number of modules running at the same time if less than 3 GB of free RAM is available on your system. Owners of outdated and weak computers are recommended to run no more than one module of each type at a time.

Working with modules
------------

By default, no modules are enabled. Before you start working with the Open Server Panel, make sure that you have enabled the modules you need.

All modules are configured to use only local IP addresses (except Bind and Unbound), standard ports for them and standard logins, passwords or any restrictions are not used by default. You can always change these settings yourself at your discretion.

:information_source: **Attention:** It is not possible to run PostgreSQL modules with account Control (UAC) disabled or with Administrator rights!

:warning: **Important!** Do not run Open Server Panel on public IP without additional protection and prior careful configuration, this is extremely dangerous and can lead to unauthorized access to your computer, up to full control over the system and loss of all files.

Be sure to set strong passwords for all users (if the module has such an opportunity) and configure remote access rights before you launch any module on a public IP (if you plan to).

### Types of modules ###

The Open Server Panel includes active (startup) and passive (non-startup) modules. Passive modules (Git, Perl, etc.) are used as add-ons for active modules or for the working environment in the console.

Any modules can be turned on in parallel and do not interfere with each other's work in any way. Each module has its own Windows-isolated environment and does not conflict with other similar software on your system. In parallel, even modules of the same type can be enabled, for example: MySQL-5.5 and MySQL-8.0.

### Initialization ###

When the program starts, all available modules are initialized, during which their configuration is read and checked, temporary files are created and data is written to the HOSTS file. Thus, you can always use the console utilities and commands of the module, regardless of whether it is enabled now or not, but do not forget that some utilities and commands may not work when the module is turned off. This can be useful if you need to repair databases, update the data warehouse before starting the module, check the temporary configuration file for correctness, as well as in many other situations.

```mermaid
%%{init: {'theme':'forest'}}%%
graph TD;

      A(Launching<br>the Open Server Panel)-->B(Initializing the module);
      B-->|"&nbsp;Failure&nbsp;"| C(Status<br>'Error');
      B-->|"&nbsp;Success&nbsp;"| D(Determining the module type);
      D-->|"&nbsp;Passive module&nbsp;"| E(Status<br>'Initialized');
      D-->|"&nbsp;Active module&nbsp;"| F(Status<br>'Disabled');
      F-->|"&nbsp;If enabled&nbsp;"| G(Launching);
      G-->|"&nbsp;Failure&nbsp;"| C;
      G-->|"&nbsp;Success&nbsp;"| H(Status<br>'Enabled');
      H-->|"&nbsp;If the process died&nbsp;<br>&nbsp;during the probation period&nbsp;"| C;
      H-->|"&nbsp;If the process has died&nbsp;"| G;
```

### Connecting ###

To connect to modules from PHP scripts and any third-party software, use the standard port of the module and the name of the module itself as the address (host, server), examples:

**Connecting to MySQL-5.7**

Host: MySQL-5.7 (the hostname can be used in any case, for example: mysql-5.7 or mysql-5.7.local)
<br>Port: 3306
<br>Username: root
<br>Password: (empty)

**Connecting to PostgreSQL-12**

Host: PostgreSQL-12
<br>Port: 5432
<br>Username: postgres
<br>Password: (empty)

**Connecting to MongoDB-4.4**

Host: MongoDB-4.4
<br>Port: 27017
<br>Username: (empty)
<br>Password: (empty)

**Connecting to Redis-5.0**

Host: Redis-5.0
<br>Port: 6379

etc...

For those scripts and software that check the correctness of the domain name, you can use the domain zone as the connection address.local, for example: `MySQL-5.7.local`.

### Working in the console ###

For all modules in the Open Server Panel, the environment variables have been pre-configured, and the shell/cli shell, if any, can be quickly launched. To launch the shell/cli shell of a module (if available), it is not necessary to activate or attach its environment, it is enough to use the command `osp shell ...`.

To switch between web projects in the console, create a new environment each time using separate `osp set ...` and `osp add ...` commands is not necessary, it is enough to use the command `osp project ...`, which immediately activates the project environment (the domain engine module + modules specified in the variable `project_add_modules`) and performs a transition to its root directory.

PHP modules are combined, they combine Apache and PHP, and also use the Perl module environment, so when activating the environment of any PHP module, Apache and Perl utilities will also be available to you.

Modules of different types can be combined into one common environment (the `osp add ...` command) when working in the console. When combining module environments and matching variable names in such a combined environment, the value of the variable of the module that is connected last becomes final (except for the PATH variable, whose values are combined).

Example of enabling multiple modules:

```
osp on PHP-7.4
osp on MySQL-5.7
osp on Redis-7.0
```

Example of a combination of environments of these modules without isolation from Windows (not recommended method):

```
osp reset
osp add PHP-7.4
osp add MySQL-5.7
osp add Redis-7.0
```

Example of a combination of environments of these modules with complete isolation from Windows (recommended method):

```
osp set PHP-7.4
osp add MySQL-5.7
osp add Redis-7.0
```

You will get something like this output to the console:

```
PHP-7.4: The module workflow has been successfully launched
MySQL-5.7: The module workflow has been successfully launched
Redis-7.0: The module workflow has been successfully launched
Current environment: PHP-7.4
Current environment: PHP-7.4 + MySQL-5.7
Current environment: PHP-7.4 + MySQL-5.7 + Redis-7.0
```

The current environment will allow you to simultaneously work with PHP-7.4, Apache-2.4 and Perl (since PHP is a combined module), as well as with MySQL—5.7 and Redis-7.0, for example:

```
php -v
httpd -V
perl -v
mysql -V
redis-cli -v
```

### Working with Composer ###

Composer is installed and available "out of the box", no configuration is required. To work with Composer in the console, it is enough to activate the environment of any PHP module. It is worth considering that each PHP module has its own version of Composer and a separate home directory for Composer.

Example of installing Zephyr in PHP 7.4 using Composer:

In the php.ini PHP 7.4 template `.\config\PHP-7.4\default\templates\php.ini`, we uncomment the zephir_parser extension and save the changes. Then all actions are performed in the console (Menu->Command Line Interface).

```
osp restart php-7.4
osp set php-7.4
cd %COMPOSER_HOME%
composer require phalcon/zephir
zephir help
```

Third-party extensions
------------
We have added 104 PHP extensions and 14 Apache extensions from third-party developers to the distribution. All these extensions are disabled by default, to activate the extension, it is enough to comment it out in the Apache/PHP configuration template and restart the Apache/PHP module.

### PHP Extensions ###

If an extension is not available for a certain version of PHP, it means that the extension developers either do not distribute, or have not developed, or have not compiled the windows version of the extension for this version of PHP.

| | Extension | PHP&nbsp;7.1<br><sub>VC14/TS</sub> | PHP&nbsp;7.2<br><sub>VC15/TS</sub> | PHP&nbsp;7.3<br><sub>VC15/TS</sub> | PHP&nbsp;7.4<br><sub>VC15/TS</sub> | PHP&nbsp;8.0<br><sub>VS16/TS</sub> | PHP&nbsp;8.1<br><sub>VS16/TS</sub> | PHP&nbsp;8.2<br><sub>VS16/TS</sub>
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php-amqp/php-amqp) | [amqp](https://pecl.php.net/package/amqp) | 1.9.4 | 1.10.2 | 1.11.0 | 1.11.0 | 1.11.0 | 1.11.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/krakjoe/apcu) | [apcu](https://pecl.php.net/package/APCu) | 5.1.18 | 5.1.19 | 5.1.21 | 5.1.21 | 5.1.21 | 5.1.21 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/m6w6/ext-apfd) | [apfd](https://pecl.php.net/package/apfd) |   | 1.0.2 | 1.0.3 | 1.0.3 | 1.0.3 | 1.0.3 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/nikic/php-ast) | [ast](https://pecl.php.net/package/ast) | 1.0.5 | 1.0.10 | 1.0.16 | 1.0.16 | 1.0.16 | 1.0.16 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-numbers-bitset) | [bitset](https://pecl.php.net/package/Bitset) | 3.0.1 | 3.0.1 | 3.0.1 | 3.0.1 | 3.0.1 | 3.0.1 |
[![Blackfire.io](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/link.png)](https://www.blackfire.io/) | [blackfire](https://www.blackfire.io/) | 1.86.1 | 1.86.1 | 1.86.1 | 1.86.1 | 1.86.1 | 1.86.1 | 1.86.1
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/krakjoe/cmark) | [cmark](https://pecl.php.net/package/cmark) | 1.1.0 | 1.1.0 | 1.1.0 |   |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/krakjoe/componere) | [componere](https://pecl.php.net/package/componere) | 3.1.1 | 3.1.2 | 3.1.2 | 3.1.2 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/couchbase/php-couchbase) | [couchbase](https://pecl.php.net/package/couchbase) | 2.6.1 | 3.0.4 | 3.2.2 | 3.2.2 | 3.2.2 | 3.2.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/bukka/php-crypto) | [crypto](https://pecl.php.net/package/crypto) | 0.3.1 |   | 0.3.2 | 0.3.2 | 0.3.2 | 0.3.2 |
[![GitLab](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/gitlab.png)](https://gitlab.com/Girgias/csv-php-extension) | [csv](https://pecl.php.net/package/CSV) |   |   | 0.3.1 | 0.3.1 | 0.4.1 | 0.4.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-database-dbase) | [dbase](https://pecl.php.net/package/dbase) | 7.0.1 | 7.0.1 | 7.1.1 | 7.1.1 | 7.1.1 | 7.1.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php-decimal/ext-decimal) | [decimal](https://pecl.php.net/package/decimal) | 1.3.0 | 1.3.1 | 1.4.0 | 1.4.0 | 1.4.0 | 1.4.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-system-dio) | [dio](https://pecl.php.net/package/dio) | 0.1.0 | 0.2.0 | 0.2.0 | 0.2.1 | 0.2.1 | 0.2.1 |
[![svn.php.net](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/link.png)](http://svn.php.net/viewvc/pecl/doublemetaphone/) | [doublemetaphone](https://pecl.php.net/package/doublemetaphone) | 1.0.1 | 1.0.1 | 1.0.1 | 1.0.1 | | |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php-ds/ext-ds) | [ds](https://pecl.php.net/package/ds) | 1.2.9 | 1.3.0 | 1.4.0 | 1.4.0 | 1.4.0 | 1.4.0 |
[![Bitbucket](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/bitbucket.png)](https://bitbucket.org/osmanov/pecl-ev/src/master/) | [ev](https://pecl.php.net/package/ev) |   | 1.0.9 | 1.1.5 | 1.1.5 | 1.1.5 | 1.1.5 |
[![Bitbucket](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/bitbucket.png)](https://bitbucket.org/osmanov/pecl-event/src/master/) | [event](https://pecl.php.net/package/event) | 2.4.2 | 3.0.2 | 3.0.6 | 3.0.6 | 3.0.6 | 3.0.6 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/bukka/php-fann) | [fann](https://pecl.php.net/package/fann) | 1.1.1 | 1.1.1 | 1.1.1 | 1.1.1 | 1.2.0RC2 | 1.2.0RC2 |
[![svn.php.net](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/link.png)](http://svn.php.net/viewvc/pecl/gender/) | [gender](https://pecl.php.net/package/gender) | 1.1.0 | 1.1.0 | 1.1.0 | 1.1.0 |  |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-networking-geoip) | [geoip](https://pecl.php.net/package/geoip) | 1.1.1 | 1.1.1 | 1.1.1 | 1.1.1 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php-geospatial/geospatial) | [geospatial](https://pecl.php.net/package/geospatial) | 0.2.1 | 0.2.1 | 0.2.1 | 0.3.1 | 0.3.1 | 0.3.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/grpc/grpc/tree/master/src/php/ext/grpc) | [grpc](https://pecl.php.net/package/gRPC) | 1.25.0 | 1.34.0 | 1.43.0 | 1.43.0 | 1.43.0 | 1.43.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/hprose/hprose-pecl) | [hprose](https://pecl.php.net/package/hprose) | 1.6.8 | 1.8.0 | 1.8.0 | 1.8.0 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-datetime-hrtime) | [hrtime](https://pecl.php.net/package/hrtime) | 0.6.0 | 0.6.0 | 0.6.0 | 0.6.0 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/m6w6/ext-http) | [http](https://pecl.php.net/package/pecl_http) | 3.2.3 | 3.2.3 | 3.2.4 | 3.2.5 | 4.2.2 | 4.2.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/improved-php-library/http-message) | [http_message](https://pecl.php.net/package/http_message) |  | 0.2.2 | 0.2.2 |  | | 0.2.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/ice/framework) | [ice](https://pecl.php.net/package/ice) |   | 1.7.0 | 1.7.0 | 1.8.0 | 1.8.0 |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/igbinary/igbinary/) | [igbinary](https://pecl.php.net/package/igbinary) | 3.0.1 | 3.2.14 | 3.2.14 | 3.2.14 | 3.2.14 | 3.2.14 | 3.2.14
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/Imagick/imagick) | [imagick](https://pecl.php.net/package/imagick) | 3.4.4 | 3.4.4 | 3.6.0 | 3.7.0 | 3.7.0 | 3.7.0 | 3.7.0
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/TysonAndre/immutable_cache-pecl) | [immutable_cache](https://pecl.php.net/package/immutable_cache) | | | | | 6.1.0 | 6.1.0 | 6.1.0
[![Ioncube](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/link.png)](https://www.ioncube.com/loaders.php) | [ioncube](https://www.ioncube.com/loaders.php) | 12.0.5 | 12.0.5 | 12.0.5 | 12.0.5 |   | 12.0.5 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/chrislim2888/IP2Location-PECL-Extension) | [ip2location](https://pecl.php.net/package/ip2location) |   |   | 8.1.1 | 8.1.1 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/sqmk/pecl-jsmin) | [jsmin](https://pecl.php.net/package/jsmin) |   |   | 3.0.0 | 3.0.0 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/supermetrics-public/pecl-jsonpath) | [jsonpath](https://pecl.php.net/package/jsonpath) |   |   |   | 1.0.0 | 1.0.0 | 1.0.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/m6w6/ext-json_post) | [json_post](https://pecl.php.net/package/json_post) |   | 1.0.2 | 1.1.0 | 1.1.0 | 1.1.0 | 1.1.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/laruence/php-lua) | [lua](https://pecl.php.net/package/lua) | 2.0.6 | 2.0.7 | 2.0.7 | 2.0.7 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/link.png)](https://phabricator.wikimedia.org/diffusion/MLUS/repository/master/) | [luasandbox](https://pecl.php.net/package/LuaSandbox) | | | 4.0.2 | 4.0.2 | 4.0.2 | 4.0.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-file_formats-lzf) | [lzf](https://pecl.php.net/package/lzf) | 1.6.7 | 1.6.8 | 1.7.0 | 1.7.0 | 1.7.0 | 1.7.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-mail-mailparse) | [mailparse](https://pecl.php.net/package/mailparse) | 3.0.3 | 3.1.1 | 3.1.2 | 3.1.3 | 3.1.3 | 3.1.3 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/maxmind/MaxMind-DB-Reader-php) | [maxminddb](https://pecl.php.net/package/maxminddb) |   |   | 1.11.0 | 1.11.0 | 1.11.0 | 1.11.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/websupport-sk/pecl-memcache) | [memcache](https://pecl.php.net/package/memcache) | 8.2 | 8.2 | 8.2 | 8.2 | 8.2 | 8.2 | 8.2
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php-memcached-dev/php-memcached) | [memcached](https://pecl.php.net/package/memcached) | 3.1.4 | 3.1.5 | 3.1.5 | 3.2.0 | 3.2.0 | 3.2.0  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/mongodb/mongo-php-driver) | [mongodb](https://pecl.php.net/package/mongodb) | 1.6.0 | 1.15.1 | 1.15.1 | 1.15.1 | 1.15.1 | 1.15.1 | 1.15.1
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/msgpack/msgpack-php) | [msgpack](https://pecl.php.net/package/msgpack) | 2.0.3 | 2.1.2 | 2.1.2 | 2.1.2 | 2.1.2 | 2.2.0RC1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/microsoft/mysqlnd_azure) | [mysqlnd_azure](https://pecl.php.net/package/mysqlnd_azure) | | 1.1.1 | 1.1.1 | 1.1.1 | 1.1.1 |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-database-mysql_xdevapi) | [mysql_xdevapi](https://pecl.php.net/package/mysql_xdevapi) | 8.0.18 | 8.0.22 | 8.0.27 | 8.0.28 | 8.0.28 |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-web_services-oauth) | [oauth](https://pecl.php.net/package/oauth) | 2.0.3 | 2.0.7 | 2.0.7 | 2.0.7 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/census-instrumentation/opencensus-php) | [opencensus](https://pecl.php.net/package/opencensus) | 0.2.2 | 0.2.2 |   |   |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/krakjoe/parallel) | [parallel](https://pecl.php.net/package/parallel) | 0.8.3 | 1.1.4 | 1.1.4 | 1.1.4 |  |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/weltling/parle) | [parle](https://pecl.php.net/package/parle) | 0.8.1 | 0.8.1 | 0.8.2 | 0.8.2 | 0.8.2 |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/krakjoe/pcov) | [pcov](https://pecl.php.net/package/pcov) | 1.0.6 | 1.0.6 | 1.0.11 | 1.0.11 | 1.0.11 | 1.0.11 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/flaupretre/pecl-pcs) | [pcs](https://pecl.php.net/package/pcs) | 1.3.3 | 1.3.7 | 1.3.7 | 1.3.7 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/pcsc-for-php/pcsc) | [pcsc](https://pecl.php.net/package/pcsc) |   |   | 0.5.1 | 0.5.1 | 0.5.1 | 0.5.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/Microsoft/msphpsql) | [pdo_sqlsrv](https://pecl.php.net/package/pdo_sqlsrv) | 5.6.1 | 5.8.1 | 5.9.0 | 5.10.1 | 5.11.0 | 5.11.0 | 5.11.0
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/phalcon/cphalcon) | [phalcon](https://pecl.php.net/package/phalcon) | 3.4.5 | 4.1.0 | 4.1.2 | 5.2.1 | 5.2.1 | 5.2.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/m6w6/ext-propro) | [propro](https://pecl.php.net/package/propro) | 2.1.0 | 2.1.0 | 2.1.0 | 2.1.0 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/jbboehr/php-psr) | [psr](https://pecl.php.net/package/psr) | 0.7.0 | 1.0.1 | 1.2.0 | 1.2.0 | 1.2.0 | 1.2.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/LawnGnome/php-radius) | [radius](https://pecl.php.net/package/radius) | 1.4.0b1 | 1.4.0b1 | | 1.4.0b1 | | |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/m6w6/ext-raphf) | [raphf](https://pecl.php.net/package/raphf) | 2.0.1 | 2.0.1 | 2.0.1 | 2.0.1 | 2.0.1 | 2.0.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/cataphract/php-rar) | [rar](https://pecl.php.net/package/rar) | 4.0.0 | 4.2.0 | 4.2.0 | 4.2.0 | 4.2.0 | 4.2.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/arnaud-lb/php-rdkafka) | [rdkafka](https://pecl.php.net/package/rdkafka) | 3.1.2 | 4.1.2 | 5.0.2 | 6.0.1 | 6.0.1 | 6.0.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/phpredis/phpredis) | [redis](https://pecl.php.net/package/redis) | 5.1.1 | 5.3.2 | 5.3.5 | 5.3.7 | 5.3.7 | 5.3.7 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/pmjones/ext-request) | [request](https://pecl.php.net/package/request) |   |   | 2.0.0 | 2.0.0 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-processing-rrd) | [rrd](https://pecl.php.net/package/rrd) | 2.0.1 |   | 2.0.3 | 2.0.3 | 2.0.3 |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/krakjoe/sandbox) | [sandbox](https://pecl.php.net/package/sandbox) | 0.1.3 | 0.1.3 | 0.1.3 | 0.1.3 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/DomBlack/php-scrypt) | [scrypt](https://pecl.php.net/package/scrypt) | 1.4.2 | 1.4.2 | 1.4.2 | 1.4.2 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/SeasX/SeasLog) | [seaslog](https://pecl.php.net/package/SeasLog) | 2.0.2 | 2.1.0 | 2.2.0 | 2.2.0 | 2.2.0 | 2.2.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php-kafka/php-simple-kafka-client) | [simple_kafka_client](https://pecl.php.net/package/simple_kafka_client) |   |   | 0.1.4 | 0.1.4 | 0.1.4 | 0.1.4 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/jedisct1/libsodium-php) | [sodium](https://pecl.php.net/package/libsodium) | 2.0.22 | built-in | built-in | built-in | built-in | built-in | built-in
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-search_engine-solr) | [solr](https://pecl.php.net/package/solr) | 2.4.0 | 2.5.1 | 2.5.1 | 2.5.1 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/Microsoft/msphpsql) | [sqlsrv](https://pecl.php.net/package/sqlsrv) | 5.6.1 | 5.8.1 | 5.9.0 | 5.10.1 | 5.11.0 | 5.11.0 | 5.11.0
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-text-ssdeep) | [ssdeep](https://pecl.php.net/package/ssdeep) | 1.1.0 | 1.1.0 | 1.1.0 | 1.1.0 |  |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-networking-ssh2) | [ssh2](https://pecl.php.net/package/ssh2) | 1.2 | 1.2 | 1.3.1 | 1.3.1 | 1.3.1 | 1.3.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-math-stats) | [stats](https://pecl.php.net/package/stats) | 2.0.3 | 2.0.3 | 2.0.3  | 2.0.3 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/link.png)](http://svn.php.net/viewvc/pecl/stem/) | [stem](https://pecl.php.net/package/stem) | 1.5.1 | 1.5.1 |  | 1.5.1 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-tools-stomp) | [stomp](https://pecl.php.net/package/stomp) | 2.0.2 | 2.0.2 |   | 2.0.2 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/ianbarber/php-svm) | [svm](https://pecl.php.net/package/svm) | 0.2.3 | 0.2.3 | 0.2.3 | 0.2.3 | 0.2.3 | 0.2.3 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-system-sync) | [sync](https://pecl.php.net/package/sync) | 1.1.1 | 1.1.1 | 1.1.2 | 1.1.2 | 1.1.2 | 1.1.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/laruence/taint) | [taint](https://pecl.php.net/package/taint) | 2.0.5 | 2.1.0 | 2.1.0 | 2.1.0 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/TysonAndre/pecl-teds) | [teds](https://pecl.php.net/package/teds) |   |   |   |   | 1.2.3 | 1.2.3 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-datetime-timezonedb) | [timezonedb](https://pecl.php.net/package/timezonedb) | 2019.2 | 2023.3 | 2023.3 | 2023.3 | 2023.3 | 2023.3 | 2023.3
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-math-trader) | [trader](https://pecl.php.net/package/trader) | 0.5.0 | 0.5.0 | 0.5.1 | 0.5.1 | 0.5.1 | 0.5.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/derickr/pecl-translit) | [translit](https://pecl.php.net/package/translit) | 0.6.3 | 0.7.1 | 0.7.1 | 0.7.1 | 0.7.1 | 0.7.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-php-uploadprogress) | [uploadprogress](https://pecl.php.net/package/uploadprogress) |   | 1.1.3 | 2.0.2 | 2.0.2 | 2.0.2 | 2.0.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/amphp/ext-uv) | [uv](https://pecl.php.net/package/uv) | 0.2.4 | 0.2.4 | 0.2.4 | 0.2.4 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/TysonAndre/var_representation) | [var_representation](https://pecl.php.net/package/var_representation) |   | 0.1.4 | 0.1.4 | 0.1.4 | 0.1.4 | 0.1.4 | 0.1.4
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-caching-varnish) | [varnish](https://pecl.php.net/package/varnish) | 1.2.4 | 1.2.4 | 1.2.6 | 1.2.6 | 1.2.6 | 1.2.6 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/colder/php-weakref) | [weakref](https://pecl.php.net/package/weakref) | 0.3.3 | 0.3.3 |   |   |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/tysonandre/pecl-weakreference_bc) | [weakreference_bc](https://pecl.php.net/package/weakreference_bc) |   |   | 0.4.1 | 0.4.1 |   |   |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/win32service/win32service) | [win32service](https://pecl.php.net/package/win32service) | 0.4.1 | 0.4.2 | 0.4.2 | 0.4.2 | 1.0.2 | 1.0.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/xdebug/xdebug) | [xdebug](https://pecl.php.net/package/xdebug) | 2.9.8 | 3.1.6 | 3.1.6 | 3.1.6 | 3.2.1 | 3.2.1 | 3.2.1
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-text-xdiff) | [xdiff](https://pecl.php.net/package/xdiff) | 2.0.1 | 2.0.1 | 2.1.0 | 2.1.0 | 2.1.0 | 2.1.0 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/longxinH/xhprof) | [xhprof](https://pecl.php.net/package/xhprof) |   | 2.2.3 | 2.3.5 | 2.3.5 | 2.3.5 | 2.3.5 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/viest/php-ext-xlswriter) | [xlswriter](https://pecl.php.net/package/xlswriter) | 1.5.2 | 1.5.2 | 1.5.2 | 1.5.2 | 1.5.2 | 1.5.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-xml-xmldiff) | [xmldiff](https://pecl.php.net/package/xmldiff) | 1.1.2 | 1.1.2 | 1.1.3 | 1.1.3 | 1.1.3 | 1.1.3 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/laruence/yac) | [yac](https://pecl.php.net/package/yac) | 2.0.2 | 2.2.1 | 2.3.1 | 2.3.1 | 2.3.1 | 2.3.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/laruence/yaconf) | [yaconf](https://pecl.php.net/package/yaconf) | 1.0.7 | 1.1.0 | 1.1.1 | 1.1.1 | 1.1.1 | 1.1.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/laruence/yaf) | [yaf](https://pecl.php.net/package/yaf) | 3.0.8 | 3.2.5 | 3.3.4 | 3.3.4 | 3.3.4 | 3.3.4 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/php/pecl-file_formats-yaml) | [yaml](https://pecl.php.net/package/yaml) | 2.0.4 | 2.2.1 | 2.2.2 | 2.2.2 | 2.2.2 | 2.2.2 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/laruence/yar) | [yar](https://pecl.php.net/package/yar) | 2.0.5 | 2.1.2 | 2.2.1 | 2.2.1 | 2.2.1 | 2.2.1 |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github-blue.png)](https://github.com/zephir-lang/php-zephir-parser) | [zephir_parser](https://pecl.php.net/package/zephir_parser) | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3 | 1.5.3
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/zeromq/php-zmq) | [zmq](https://pecl.php.net/package/zmq) | 1.1.3 | 1.1.3 |  |  |  |  |
[![GitHub](https://github.com/OSPanel/OpenServerPanel/raw/main/resources/images/github.png)](https://github.com/kjdev/php-ext-zstd) | [zstd](https://pecl.php.net/package/zstd) |   | 0.9.0 | 0.11.0 | 0.11.0 | 0.11.0 | 0.11.0 |

### Features of connecting PHP extensions ###

:warning: **Important!** Do not change the order of connection of extensions in the PHP configuration template. Extensions are connected in the order of dependence on each other and may not work if the order of their activation is changed.

| Extension | Dependence | Incompatibility |
| :---: | :---: | :---: |
| blackfire |  | opcache, opencensus, pcov, xdebug, xhprof |
| crypt | openssl | | 
| ev | openssl, sockets | |
| event | openssl, sockets | |
| exif | mbstring | |  
| http | curl, intl, propro, psr, raphf, sockets | | 
| http_message | psr | | 
| mailparse | mbstring | | 
| memcached | igbinare |  |
| oauth | curl | | 
| opcache | | blackfire<br>When activating xdebug or pcov, Jit compilation is disabled! |
| opencensus | | blackfire, pcov, xdebug, xhprof |
| pcov | | blackfire, opencensus, xdebug, xhprof | 
| phalcon | curl, fileinfo, gd2, gettext,<br>imagick, mbstring, openssl, pdo | | 
| rdkafka | | simple_kafka_client | 
| simple_kafka_client | | rdkafka | 
| solr | curl | | 
| ssh2 | openssl | | 
| stomp | openssl | | 
| xdebug |  | blackfire, opencensus, pcov, xhprof |
| xhprof |  | blackfire, opencensus, pcov, xdebug |
| yac | | Simultaneous activation in several PHP modules is unacceptable! | 
| yar | curl | | 

### Apache Extensions ###

| Расширение | Apache<br><sub>2.4.41/VC14<br>(PHP&nbsp;7.1.33)</sub> | Apache<br><sub>2.4.54/VC15<br>(PHP&nbsp;7.2.34)</sub> | Apache<br><sub>2.4.54/VC15<br>(PHP&nbsp;7.3.33)</sub> | Apache<br><sub>2.4.54/VC15<br>(PHP&nbsp;7.4.33)</sub> | Apache<br><sub>2.4.56/VS16<br>(PHP&nbsp;8.0.28)</sub> | Apache<br><sub>2.4.56/VS16<br>(PHP&nbsp;8.1.17)</sub> | Apache<br><sub>2.4.56/VS17<br>(PHP&nbsp;8.2.4)</sub>
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [mod_antiloris](https://www.monshouwer.eu/download/mod_antiloris/) | 0.6.0 | 0.6.0 | 0.6.0 | 0.6.0 | 0.6.0 | 0.6.0 | 0.6.0 |
| [mod_apreq2](https://httpd.apache.org/apreq/docs/libapreq2/group__mod__apreq2.html) | 2.15 | 2.16 | 2.16 | 2.16 | 2.16 | 2.16 | 2.16 |
| [mod_authn_ntlm](https://github.com/YvesR/mod_authn_ntlm) | 1.0.8 | 1.0.8 | 1.0.8 | 1.0.8 | 1.0.8 | 1.0.8 | 1.0.8 |
| [mod_fcgid](https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html) | 2.3.9 | 2.3.10 | 2.3.10 | 2.3.10 | 2.3.10 | 2.3.10 | 2.3.10 |
| [mod_jk](https://tomcat.apache.org/connectors-doc/reference/apache.html) | 1.2.42 | 1.2.46 | 1.2.46 | 1.2.46 | 1.2.48 | 1.2.48 | 1.2.48 |
| [mod_limitipconn](https://dominia.org/djao/limitipconn2.html) | 0.24 | 0.24 | 0.24 | 0.24 | 0.24 | 0.24 | 0.24 |
| [mod_log_dbd](https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/) | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 |
| [mod_log_rotate](https://github.com/JBlond/mod_log_rotate) | 1.00a | 1.00a | 1.00a | 1.00a | 1.0.2 | 1.0.2 | 1.0.2 |
| [mod_maxminddb](https://github.com/maxmind/mod_maxminddb) | | 1.1.0 | 1.1.0 | 1.1.0 | 1.2.0 | 1.2.0 | 1.2.0 |
| [mod_perl](https://perl.apache.org) | 2.0.11 | 2.0.12 | 2.0.12 | 2.0.12 | 2.0.12 | 2.0.12 | 2.0.12 |
| [mod_vhost_dbd](https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/) | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 | 1.0.6 |
| mod_view | 2.2 | 2.2 | 2.2 | 2.2 | 2.2 | 2.2 | 2.2 |
| [mod_watch](https://github.com/pld-linux/apache-mod_watch) | 4.3P | 4.3P | 4.3P | 4.3P | 4.3P | 4.3P | 4.3P |
| [mod_xsendfile](https://tn123.org/mod_xsendfile/) | 1.0-P1 | 1.0-P1 | 1.0-P1 | 1.0-P1 | 1.0-P1 | 1.0-P1 | 1.0-P1 |
