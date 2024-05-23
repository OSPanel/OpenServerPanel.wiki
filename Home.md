Attention!
------------
This documentation has been translated into English using machine technologies. The text may contain typos, inaccuracies and semantic errors.

## Introduction

Open Server Panel is a powerful alternative to [WAMP](https://en.wikipedia.org/wiki/WAMP) stacks like Xampp, Wampserver, Herd, EasyPHP, Vertrigo, and similar solutions. This application runs on the Windows operating system, supports Apache and Nginx as web servers, and provides the ability to run various versions of PHP, MySQL, PostgreSQL, MongoDB, and other popular modules. If you have experience with similar software, mastering Open Server Panel will be straightforward.

The application can be used in both stationary and portable modes. In portable mode, you can freely move the program folder across the disk or copy it to another computer. However, note that on older versions of Windows, full portability may be limited (due to the 255-character path limit). The package includes the [System Preparation Tool](https://github.com/OSPanel/SysPrepTool), designed to prepare Windows for working with Open Server Panel. It requires administrator rights to run.

You can manage Open Server Panel in three ways:

* Web interface (under development).
* Command-line interface (CLI).
* System tray menu.

## Key Changes

Open Server Panel 6 is a completely redesigned product written from scratch.

### Advantages of OSPanel 6

* **Full Customization:** Users have full access to the settings of all modules.
* **Flexible Management:** Management is carried out through the console, tray menu, or web interface (in development).
* **Reliable Process Control:** Monitoring and automatic recovery after failures.
* **Parallel Module Operation:** Ability to run all modules simultaneously, including launching multiple versions of the same module (e.g., MySQL 5.5 and MySQL 8.0).
* **Configuration Profiles:** Creating profiles with individual module settings, including configurations and data.
* **Domain Personalization:** Individual settings for each domain, from IP address to PHP version.
* **Built-in SSL and IPv6 Support:** Works "out of the box" and does not require additional configuration.
* **Optimized Environment:** Pre-configured environment for each module, including quick access to shell/cli.
* **Convenient Environment Switching:** Instant switching between environments in the console.
* **Rich Set of PHP Extensions:** Over 115 available extensions.
* **Built-in Functionality:** Task scheduler and SMTP server.
* **Composer and Node.js:** Managing Node.js versions with NVM. Composer is available in all PHP modules.
* **Improved Stability:** No bugs, freezes, or encoding issues.
* **Accessibility:** All settings, templates, language files, and documentation are available on GitHub.

### Disadvantages of OSPanel 5

* **Limited PHP Compatibility:** It is not possible to connect different PHP versions for different projects.
* **Lack of Environment Configuration:** Inability to configure the environment of modules, which makes it difficult to work with them in the console.
* **Difficulties Adding Modules:** Adding non-standard modules is impossible due to hardcoded launch commands in the program code.
* **Encoding Issues:** Modules may not start due to incorrect encoding of configuration files in some Windows configurations.
* **Risk of Data Corruption:** There is a possibility of database corruption when Windows shuts down.
* **Unstable Module Operation:** The outdated method of launching modules negatively affects their stability.
* **Limited Set of PHP Extensions:** Small selection of PHP extensions and limited Apache and PHP configuration options.
* **Lack of Checks:** Insufficient checks of the file system and system settings.
* **Task Scheduler Failures:** Failures are possible during prolonged operation of the task scheduler.
* **Compatibility Issues:** Compatibility issues with new versions of Windows.
* **Outdated Code:** Many other issues typical of outdated software.

Open Server Panel 6 is a significant step forward in the development of the platform, offering improved functionality, stability, and security. Upgrading to the new version is recommended for increased development efficiency.

## System Requirements

For Open Server Panel to function properly, the following is required:

| Component | Requirements |
|---|---|
| Operating System | Windows 10 (version 1607 or later), Windows Server 2016 or later.<br>32-bit systems are not supported.<br>Versions for Linux and MacOS are not available. |
| Hardware Resources | At least 3 GB of RAM and 10 GB of free disk space. |
| Required Software | MSVC++ 2005-2022 Redistributable Packages (x86/x64, included). |
| File System | NTFS (network drives are not supported). |

**Note:** With limited RAM (less than 3 GB), it may be necessary to limit the number of modules running simultaneously. On low-performance computers, it is recommended to run no more than one module of each type at a time.

### Support for Legacy Operating Systems

Open Server Panel can run on older versions of Windows (x64), but with some limitations:

* Not all modules are available.
* File paths cannot exceed 255 characters.

| Operating System | Version Number | Support Level |
|---|---|---|
| Windows 7 SP1 | 6.1.7601 | Limited |
| Windows Server 2008 R2 SP1 | 6.1.7601 | Limited |
| Windows Home Server 2011 | 6.1.8400 | Limited |
| Windows Server 2012 | 6.2.9200 | Limited |
| Windows 8 | 6.2.9200 | Limited |
| Windows 8.1 | 6.3.9600 | Limited |
| Windows Server 2012 R2 | 6.3.9600 | Limited |
| Windows 10 v1507 | 10.0.10240 | Limited |
| Windows 10 v1511 | 10.0.10586 | Limited |

## Getting Started

### Directory Structure

    .
    ├── addons                    # Add-ons
    │   └── <addon_name>          # Main addon directory
    │       └── ospanel_data      # Service files (source settings and configurations)
    ├── bin                       # Common executable files
    ├── config                    # Settings
    │   ├── <module_name>         # Module settings
    │   │   ├── default           # Default profile directory
    │   │   │   ├── templates     # Configuration templates
    │   │   │   └── settings.ini  # Module settings for the Default profile
    │   │   └── module.ini        # Basic module settings (on/off + profile name)
    │   ├── menu.ini              # Menu settings
    │   └── program.ini           # Program settings
    ├── data                      # Data storage (databases, etc.)
    ├── home                      # User projects (domains)
    ├── licenses                  # Licenses for third-party components
    ├── logs                      # Log files
    │   ├── domains               # Project logs
    │   └── mail                  # Mail storage
    ├── modules                   # Modules
    │   └── <module_name>         # Main module directory
    │       └── ospanel_data      # Service files (source settings and configurations)
    ├── system                    # Program service directory
    │   └── lang                  # Language files
    ├── temp                      # Temporary files
    └── user                      # User data
        └── ssl                   # Custom SSL files (keys, certificates, etc.)

### Installation Recommendations

* **Operating System:** For optimal performance, it is recommended to use Windows 10 or later.
* **Installation Location:** Install Open Server Panel on an SSD drive, if available, to improve module performance.
* **Unsupported Configurations:**
    * **USB Flash Drives:** It is not recommended to use USB flash drives to install Open Server Panel, as this can lead to rapid device wear and significantly reduce performance.
    * **External Drives with USB 2.0:** Using external storage devices with the outdated USB 2.0 interface is not recommended due to low data transfer speeds.

### Installation

1. **Downloading the Distribution:**
    * Download the Open Server Panel distribution from the official website: [https://ospanel.io/download/](https://ospanel.io/download/)

2. **Choosing the Installation Directory:**
    * It is recommended to install Open Server Panel to the root of a drive (for example, `C:\OSPanel`).
    * **Allowed Characters in the Directory Path:** `A-Za-z0-9-+\_.\:`
    * **Portable Installation:** Choose this option only if you plan to use Open Server Panel on different computers and are installing it on a portable drive. In other cases, standard installation is recommended.

3. **Running the System Preparation Tool:**
    * After the installation is complete, run the **System Preparation Tool**. This utility requires administrator rights to run.
    * **Exceptions:** Running the **System Preparation Tool** is not required if you are only installing missing modules, and the same version of Open Server Panel is already installed.

4. **Configuring the Firewall/Antivirus:**
    * **Exceptions:** Add the Open Server Panel directory to your firewall/antivirus exceptions.
    * **Protecting the [HOSTS](https://en.wikipedia.org/wiki/Hosts_(file)) File:** If your firewall/antivirus is protecting the HOSTS file and ignoring added exceptions, disable this feature.

**Important:** Incorrect firewall/antivirus configuration can significantly reduce the performance of Open Server Panel. Constantly scanning files used by modules creates an additional load on the system. On older computers with HDD drives, this can lead to a serious drop in performance, making it practically impossible to work with Open Server Panel.

### First Launch

**Important:** Running Open Server Panel with administrator rights is **not recommended**. This can pose a potential security risk and is not a requirement for the program to work.

1. **Launching the Program:**
    * Launch Open Server Panel from the Start menu or manually by running the `.\bin\ospanel.exe` file (for portable installation).
    * Make sure the Open Server Panel icon appears in the Windows [notification area](https://en.wikipedia.org/wiki/Notification_area).

2. **Analyzing Launch Errors (if necessary):**
    * If the program does not start, check the log file: `.\logs\general.log`.
    * **Common Web Server Errors:**
        * `Address already in use (#10048 in listen: Bind)`: The specified IP address and port are already in use by another application. Change the [IP/port settings](https://github.com/OSPanel/OpenServerPanel/wiki#section-main) in the Open Server Panel configuration or in the settings of the conflicting application.
        * `Permission denied (#10013 in listen: Bind)`: Permission to use the specified IP address and port is denied. Configure the system firewall to allow Open Server Panel network access.

3. **Launching the CLI Interface:**
    * Open the CLI interface: **Menu** -> **Command Line Interface**.
    * **Error** `The system cannot write to the specified device`: Change the console font to one compatible with UTF-8 encoding (for example, Consolas) and restart the CLI interface.
    * **Checking Logs:** Run the command `osp log general` in the CLI interface to check for errors or warnings in the program log.

4. **Initializing the Root CA Certificate (if necessary):**
    * If the root CA certificate was not created during installation, run the command `osp cacert init` in the CLI interface.

5. **Preparing the System (if necessary):**
    * If the **System Preparation Tool** was not run during installation, run it using the command `osp sysprep` in the CLI interface.
    * **Important:** After completing the system preparation, be sure to restart your computer.

**Warning:** Open Server Panel will not work correctly without first preparing the system using the System Preparation Tool. Learn more about the utility's functions [here](https://github.com/OSPanel/SystemPreparationTool?tab=readme-ov-file#system-preparation-tool).

### Installing Additional Modules

To install additional modules, run the Open Server Panel installer again.

### Using the Portable Version on Another Computer

When using the portable version of Open Server Panel on another computer, you need to install the root SSL certificate and prepare the system on that computer. To do this, launch the CLI interface and run the commands `osp cacert init` and `osp sysprep`.

## Creating Projects

### Setting Up Project Search Paths

1. **Open the Configuration File:** `.\config\program.ini`

2. **Specify Paths to Projects:**
    * In the `projects_search_path` parameter, list the drives or directories where your projects are located, separated by semicolons (`;`).
    * **Allowed Characters:** `A-Za-z0-9-+_.\:`
    * **Example:** `projects_search_path = C:\OSPanel\home;D:\projects`

3. **Save the changes** and **restart** Open Server Panel.

### Creating a Project Configuration File

1. **Create a Directory:** In the root directory of each project, create a subdirectory named `.osp`.

2. **Create a Configuration File:** Inside the `.osp` directory, create a file named `project.ini` with the following content:

    ```ini
    [domain_name]
    ```
    Replace `[domain_name]` with the desired domain name for your project.

### Choosing the Server Configuration

After restarting Open Server Panel, you can select the desired PHP and Nginx versions for your projects through the program menu.

**Web Server Organization Options:**

* **Apache + PHP:** Select only the PHP module for your project.
* **Nginx + Apache + PHP:** Select the Nginx and PHP modules for your project. In this configuration, Nginx acts as a proxy server.
* **Nginx + PHP-FCGI:** Select the Nginx and PHP-FCGI modules for your project.
* **Nginx Only (without PHP):** Select only the Nginx module for your project.

**Important:**

* To access the domain in a browser, you need to enable the corresponding PHP engine and/or Nginx engine.
* Enable other modules required for your project to work.
* PHP modules without the `FCGI` prefix are composite modules `Apache-2.4.x + PHP-x.x.x` and are named as such for ease of selection in the console.

### Importing the Root SSL Certificate

If your browser does not use the Windows certificate store (for example, Firefox), manually import the Open Server Panel root certificate:

1. **Firefox:** **Settings** -> **Privacy & Security** -> **Certificates** -> **View Certificates...** -> **Authorities** tab -> **Import...**
2. **Path to the Certificate:** `data\ssl\root\cert.crt`

**Important:** Repeat the certificate import after each regeneration of the root certificate using the command `osp cacert init`.

### Additional Information

* Detailed information about project configuration is available [here](https://github.com/OSPanel/OpenServerPanel/wiki#setting-up-projects).
* Examples of domains available by default after installing Open Server Panel can be found in the `home` directory.

## Working in the Console

### Choosing the Console

Open Server Panel uses `CMD.exe` (the standard Windows command-line interpreter) by default. To view environment variables and their values, use the `set` command.

**Recommendation:** For a more convenient and modern experience, it is recommended to install and use **[Windows Terminal](https://github.com/microsoft/terminal)**. Windows Terminal is a new application for working with the command line that supports various shells, including Command Prompt, PowerShell, and WSL.

You can control the console selection using the `use_win_terminal` parameter in the configuration file.

**Important:**

* **PowerShell is not supported.** Do not use PowerShell to work with Open Server Panel.
* When using Windows Terminal, choose the **"Command Prompt"** profile, not **"Windows PowerShell"**.

### Management (CLI)

```
Usage: osp <command> [<arguments>]

Environment Management:

add     <MODULE|ADDON>      Merge the environment of the module/addon with the current environment
info                        Show information about the current environment
project <DOMAIN>   [start]  Activate the project environment and navigate to its root directory
                            Use [start] to launch the project (if configured)
reset   [init]              Reset the current environment (original system environment)
                            Use [init] to initialize the command line interface
use     <MODULE|ADDON>      Apply the environment of the specified module or addon
                            If the module is disabled, then working with some of its utilities or
                            commands, including working with data (databases), may be unavailable!

Module Management:

init    <MODULE> [PROFILE]  Reread module settings and recreate temporary files (configurations)
                            Specify a new active module settings profile if necessary
                            This command is not available for modules that are currently active!
                            Reapply the module environment (using the "use" or "add" command) if it
                            is currently active, and the settings or settings profile have changed!
off     <MODULE>            Disable the module
on      <MODULE> [PROFILE]  Enable the module (specify a new active profile if necessary)
restart <MODULE> [PROFILE]  Restart the module (specify a new active profile if necessary)
shell   <MODULE>            Launch the module's shell or command line interface (if available)
status  <MODULE>            Show module status information

Node.js Management:

node    install <N> [ARCH]  Install Node.js version. As version number <N> you can specify
                            a specific version, "latest" for the latest current version, or "lts"
                            for the latest LTS version. Set the [ARCH] parameter to 32 or 64 to
                            install the 32-bit or 64-bit version (default), or specify
                            "all" to install both versions simultaneously. To work with the
                            environment of the new Node.js, use the commands "osp use Node-x.x.x"
                            and "osp add Node-x.x.x", specifying the version number with a prefix.
node    list   [available]  Show a list of installed Node.js versions
                            Use the [available] flag to view available Node.js versions
node    mode    <N> [ARCH]  Show the current bitness of Node.js version <N>
                            Set [ARCH] to 32 or 64 to change the current bitness
node    node_mirror  [URL]  Set the node mirror. Default: https://nodejs.org/dist/
                            Leave [URL] blank to set the default URL
node    npm_mirror   [URL]  Set the npm mirror. Default: https://github.com/npm/cli/archive/
                            Leave [URL] blank to set the default URL
node    proxy        [URL]  Set the proxy server to use when downloading Node.js
                            Leave [URL] blank to view the current proxy
                            Set [URL] to "none" to disable the proxy
node    uninstall <N>       Uninstall a previously installed version of Node.js

Other Commands:

addons                      Show information about addons
cacert  <init|show|deinit>  Generate and install|show|remove the root certificate (CA)
                            When installing a new one, old root certificates (CA) will be deleted
convert <DOMAIN>            Convert domain name from/to Punycode
exit                        Terminate the program (the current environment will be reset)
log     <PATTERN> [N]       Show logs by file path filter (last N lines)
                            Use a regular expression to select the logs to display
                            Show all logs for the PHP-8.0 module: osp log php-8\.0
                            Show all domain access logs: osp log domains\\(.+)_access
                            Show all program logs: osp log "\\(general|api|scheduler|smtp)"
                            Show all available logs (last 15 lines): osp log . 15
modules                     Show information about modules
projects                    Show information about projects
status                      Show the status of all systems (tasks, domains, addons and modules)
sysprep [silent|ssd]        Run the operating system preparation tool
                            Add [silent] to run system preparation in silent mode
                            The [ssd] flag is similar to [silent] (with optimized settings for SSD)
                            Silent preparation occurs automatically and without progress tracking,
                            after the procedure is completed, a reboot will be performed!
tasks                       Show scheduler task information
version                     Show program version information

Usage examples:

osp exit & ospanel          Restart the program
osp use PostgreSQL-9.6      Applying the PostgreSQL-9.6 module environment in the console
osp on PHP-8.1 myprofile    Enabling PHP-8.1 module with changing the settings profile to MyProfile
osp restart mysql-8.0       Restarting the MySQL-8.0 module (the module name is case-insensitive)
osp reset & osp add bind    Merging the system environment with the Bind environment

Auxiliary Utilities:

aria2c                      Utility for downloading files via HTTP(S), (S)FTP and BitTorrent
bat                         Clone of cat (linux) with syntax highlighting and Git integration
brotli                      Open source lossless data compression utility
curl                        Command line tool for transferring data using URLs
dust                        A utility similar to du (linux), but more intuitive and understandable!
fd                          Simple and fast utility for finding records in the file system
gzip                        File compression and restoration utility using the Deflate algorithm
jq                          Lightweight and flexible command-line JSON processor
mmdbinspect                 A tool for finding records in one or more .mmdb databases
sass                        Dart Sass is a popular SASS/SCSS file compiler
sd                          An intuitive program for finding and replacing text in files
wget                        Non-interactive console program for downloading files over the network
xh                          Convenient and fast tool for sending HTTP requests
```

For the following CLI commands, the `silent` argument is available, which suppresses the output of all informational messages except warnings and error messages:

* `osp use ...`
* `osp add ...`
* `osp project ...`
* `osp reset`
* `osp reset init`

For the `osp reset init` command, instead of the `silent` argument, you can use the `noprint` argument to suppress the output of environment information.

For the following CLI commands, you can use the `all` argument instead of the module name:

* `osp init`
* `osp off`
* `osp on`
* `osp restart`
* `osp status`

**Important:** Only use the `all` argument if you are absolutely sure of your actions.

### Process Environment

A **process environment** is a set of variables and their values that determine the behavior of the operating system and applications running in that environment. These variables are used to store information required by applications and to configure system parameters.

* Each running process in the system has its own environment, so it is often referred to as the **process environment**.
* In the console, use the `set` command to view environment variables and their values.

### Environment Inheritance

Open Server Panel inherits the environment of the parent process (usually `explorer.exe`, i.e., the standard system environment) when it starts and retains it until it exits.

* All processes launched by Open Server Panel through the menu, console (only for the "System" environment), or task scheduler also inherit this environment.
* **Important:** If the environment settings in your system have changed while Open Server Panel is running, you may need to restart the program.

### Isolated Module Environment

Open Server Panel modules run in their own isolated environment, which is formed as follows:

1. **System Environment Filtering:** Variables not specified in the `allowed_env_vars` parameter of the configuration file are removed from the system environment.
2. **Adding Variables:** Variables specified in the `environment` section of the Open Server Panel settings are added to the filtered environment.

### Module Environment Management

* **Pre-Configured Environment:** All Open Server Panel modules have a ready-to-use environment that can be activated with the `osp use ...` command.
* **Quick Launch of shell/cli:** To launch the shell/cli shell of a module, use the `osp shell ...` command. No activation or attachment of the module environment is required.

### Changing the Environment

The current environment is always displayed in the console window title (or tab name), for example: `PHP-8.0 + MySQL-5.7 | Open Server Panel`.

* **Combining Environments:** Modules of different types can be combined into one environment using the `osp add ...` command.
* **Variable Name Conflicts:** If variables with the same name exist in different environments, the final variable value is taken from the environment of the module that was connected last (except for the `PATH` variable, whose values are combined).
* **Switching Between Projects:** To switch between projects in the console, use the `osp project ...` command, which activates the project environment (PHP/Nginx/Node + modules and add-ons specified by the `environment` option in the `project.ini` file) and navigates to its root directory (see `project_dir`).

**Important:** PHP modules are combined (except for modules with the `FCGI` prefix) and include Apache and PHP.

### Enabling Multiple Modules

To run multiple modules simultaneously, use the `osp on` command for each module:

```
osp on Redis-7.0
osp on MySQL-5.7
osp on PHP-7.4
```

**Important:** For correct setting of the path to the temporary files directory (variables `TMP` and `TEMP`), connect the most important module last.

### Combining Environments

#### Without `PATH` Variable Isolation

To combine the environments of several modules without isolation from the system `PATH` variable, use the following commands:

```
osp reset
osp add Redis-7.0
osp add MySQL-5.7
osp add PHP-7.4
```

#### With `PATH` Variable Isolation

To combine the environments of several modules with isolation from the system `PATH` variable, use the following commands:

```
osp use Redis-7.0
osp add MySQL-5.7
osp add PHP-7.4
```

#### Example Console Output

After executing the commands, you will see the following output in the console:

```
Redis-7.0: Module worker process started successfully
MySQL-5.7: Module worker process started successfully
PHP-7.4: Module worker process started successfully
Current environment: Redis-7.0
Current environment: Redis-7.0 + MySQL-5.7
Current environment: Redis-7.0 + MySQL-5.7 + PHP-7.4
```

#### Using the Combined Environment

Now you can work with PHP-7.4, Apache-2.4, MySQL-5.7, and Redis-7.0 simultaneously:

```
php -v
httpd -V
mysql -V
redis-cli -v
```

### Working with Development Tools

#### [Composer](https://getcomposer.org/)

* **Ready to Use:** Composer is pre-installed and ready to use without additional configuration.
* **Environment Activation:** To work with Composer in the console, activate the environment of any project or PHP module.
* **Isolated Versions:** Each PHP module has its own version of Composer and a separate home directory.

**Example of installing [Zephir](https://zephir-lang.com/) in PHP 7.4 using Composer:**

1. **Enable the Extension:** Uncomment the line `extension=zephir_parser` in the `.\config\PHP-7.4\default\templates\php.ini` file.
2. **Restart PHP:** Run the command `osp restart php-7.4` in the CLI interface (**Menu** -> **Command Line Interface**).
3. **Activate the Environment:** Run the command `osp use php-7.4`.
4. **Install Zephir:**
   ```
   cd %COMPOSER_HOME%
   composer require phalcon/zephir
   ```
5. **Verify Installation:** Run the command `zephir help`.

#### [NVM](https://github.com/nvm-sh/nvm) (Node Version Manager)

* **Built-in Tool:** NVM is included in the Open Server Panel distribution and is installed as an add-on.
* **Working Through a Layer:** Interaction with NVM is carried out through a special layer using the command `osp node ...`.
* **Important:**
    * Pay attention only to error messages from NVM.
    * Ignore NVM advice on using `nvm ...` commands - they are not available in Open Server Panel.
    * This NVM implementation is due to the fact that the original NVM does not support the simultaneous use of multiple versions of Node.js.

**Recommendation:** For convenient application launching, use [nodemon](https://nodemon.io). An example of using `nodemon` can be found [here](https://www.digitalocean.com/community/tutorials/how-to-automate-your-node-js-development-workflow-with-nodemon).

* **Configuring the Launch Command:** Specify the application launch command in the project settings using the `start_command` parameter.
* **Example:** `start_command = nodemon app.js`

## Task Scheduler

The built-in task scheduler works similarly to the [Cron](https://en.wikipedia.org/wiki/Cron) daemon in Unix systems. Scheduler tasks are described in the `<project>\.osp\tasks.ini` file.

**Important:** To apply changes to the `tasks.ini` file, you must restart Open Server Panel.

* **Base Directory:** All tasks are run in the base directory of the project (see `base_dir`).
* **Project Status:** Tasks are not executed if the project is in the "Off" or "Error" state.

### Section `[domain_name]`

Each section in the `tasks.ini` file describes a set of tasks for the project, the name of which is specified in the section title.

The task execution schedule consists of 7 columns separated by spaces. The columns specify the execution time and task settings (minute, hour, day, month, day of the week, limit, switch). The first 5 columns can contain a number, a list of numbers separated by commas, a range of numbers separated by a hyphen, the characters `*` or `/`. Columns 6-7 can only contain numbers and the `*` symbol.

```
* * * * * * * command
- - - - - - -
| | | | | | |
| | | | | | ----- enable/disable task (* or 1 - enabled, 0 - disabled)
| | | | | ------- limit on the number of launches (* or 0 - unlimited)
| | | | --------- day of the week (1-7)
| | | ----------- month (1-12)
| | ------------- day of the month (1-31)
| --------------- hour (0-23)
----------------- minute (0-59)

Examples:

15 14 1 * * * *       # execute on the 1st of every month at 14:15
0 22 * * 1-5 * *      # every weekday at 22:00
23 */2 * * * * *      # execute at 0:23, 2:23, 4:23, etc.
5 4 * * 7 * *         # execute at 4:05 on Sundays
15 10,13 * * 1,4 * *  # execute on Monday and Thursday at 10:15 and 13:15
* * * * * * *         # execute every minute
0-59/2 * * * * * *    # execute on even minutes
1-59/2 * * * * * *    # execute on odd minutes
*/5 * * * * * *       # execute every 5 minutes
* * * * * 1 0         # execute once after starting the program (task disabled)
```

You can use the following template variables in scheduled tasks:

| Variable | Description |
|---|---|
| `{root_dir}` | Open Server Panel root directory (full path) |
| `{root_drive}` | Root directory drive letter |
| `{root_path}` | Path to the Open Server Panel root directory |
| `{base_dir}` | Project base directory |
| `{host}` | Domain name (Punycode is used for internationalized domain names) |
| `{host_decoded}` | Visible domain name (without Punycode) |
| `{nginx_engine}` | Nginx engine |
| `{node_engine}` | Node.js engine |
| `{php_engine}` | PHP engine |
| `{project_dir}` | Project root directory |
| `{project_url}` | Project URL |
| `{public_dir}` | Project public directory |
| `{start_command}` | Project launch command (if configured) |
| `{terminal_codepage}` | Console encoding (see `terminal_codepage`) |

In addition to template variables, you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

Please note that if you need to execute a command within the project environment, you need to specify the path to `cmd.exe` (using the `%COMSPEC%` environment variable) and activate the project environment using `osp project` before executing the command itself.

### Executing a Command in a Project Environment

To execute a command in a project environment:

1. Specify the path to `cmd.exe` using the `%COMSPEC%` environment variable.
2. Activate the project environment using the `osp project` command before executing the command.

**Example of the `tasks.ini` file:**

```ini
[example.local]

Launch Node App         = * * * * * 1 *      "%COMSPEC%" /c "osp project {host} start"
Backup                  = */5 * * * * * *    "%COMSPEC%" /c "tar -czf {base_dir}\.osp\backup\{host_decoded}.tar.gz -C {public_dir} *"
Laravel Schedule        = * * * * * * *      "%COMSPEC%" /c "osp project {host} & php artisan schedule:run"

[forum.example.local]

Call cron.php via HTTPS = */30 * * * * * 0   wget --secure-protocol=TLSv1_2 -q --no-cache https://{host}/cron.php -O nul
Call cron.php from PHP   = 0-59/2 * * * * * * "%COMSPEC%" /c "osp project {host} & php -f cron.php"
Backup                  = */5 * * * * 1 *    "%COMSPEC%" /c "tar -czf {base_dir}\.osp\backup\{host_decoded}.tar.gz -C {public_dir} *"
```

**Example of a task with saving output to a file:**

```ini
[my-project.loc]

Test Task               = * * * * * * *      "%COMSPEC%" /c "osp project {host} & php -f {base_dir}\script.php >> {base_dir}\log.txt"
```

In this example, the task will run every minute and execute the `script.php` script using the PHP engine selected for the project. The result of the script execution will be written to the `log.txt` file.

## Working with Modules

### Basic Principles

* **Modules are disabled by default:** Before you start, enable the modules you need.
* **Parallel operation:** Modules can be launched in parallel without conflicts.
* **Isolated environment:** Each module runs in its own isolated environment, which prevents conflicts with other software.
* **Support for modules of the same type:** You can run multiple versions of the same module simultaneously (for example, MySQL 5.5 and MySQL 8.0).
* **Local IP addresses:** By default, all modules are configured to use only local IP addresses (except for Bind and Unbound).
* **Standard ports and credentials:** Standard ports and logins are used. There are no default passwords or restrictions. These settings can be changed.

**Important:**

* **PostgreSQL and UAC:** Launching PostgreSQL modules is not possible when User Account Control (UAC) is disabled or when Open Server Panel is run with administrator rights.
* **Security:** Running Open Server Panel on public IP addresses without additional protection is **extremely dangerous**. This can lead to unauthorized access to your computer, up to and including complete control over the system and data loss.

**Security recommendations:**

* **Strong passwords:** Set strong passwords for all users whenever possible.
* **Access restriction:** Configure firewall rules, allowing access to modules only from trusted IP addresses.

### Additional Features

* **Built-in mail server:** A built-in mail server is available for all PHP modules. Emails sent from PHP are saved to the `.\logs\mail` directory.
* **Support for `.user.ini`:** PHP FCGI modules support `.user.ini` files at the directory level. PHP looks for `.user.ini` in each directory, starting with the directory of the requested PHP file, and continues searching up to the root directory of the project. Only INI settings with `INI_PERDIR` and `INI_USER` modes are recognized in `.user.ini` files.

### Module Initialization

* When Open Server Panel starts, all available modules are initialized.
* During initialization, the module configuration is checked and temporary files are created.
* This allows you to use the console utilities and commands of the module, regardless of whether it is enabled or not.
* **Important:** Some utilities and commands may not work if the module is disabled.

Initializing modules without enabling them can be useful for:

* Restoring databases
* Updating the data store
* Checking temporary configuration files

### Module Launch Scheme

The diagram below shows the module launch scheme in Open Server Panel:

```mermaid
%%{init: {'theme':'forest'}}%%
graph TD;

      A(Start<br>Open Server Panel)-->B(Module Initialization);
      B-->|"Fail"| C(Status<br>'Error');
      B-->|"Success"| D(Status Check);
      D-->|"If disabled"| F(Status<br>'Disabled');
      D-->|"If enabled"| G(Module Launch);
      G-->|"Fail"| C;
      G-->|"Success"| H(Status<br>'Enabled');
      H-->|"If process<br>unexpectedly terminates<br>during probation"| C;
      H-->|"If process<br>unexpectedly terminates"| G;
```

**Description:**

1. **Start Open Server Panel:** When Open Server Panel starts, all available modules are initialized.
2. **Module Initialization:** The module configuration is checked and temporary files are created.
3. **"Error" Status:** If initialization fails, the module enters the "Error" state.
4. **Status Check:** If initialization is successful, the module status is checked (enabled/disabled).
5. **"Disabled" Status:** If the module is disabled, it remains in this state.
6. **Module Launch:** If the module is enabled, it is launched.
7. **"Enabled" Status:** If the launch is successful, the module enters the "Enabled" state.
8. **Process Termination During Probation:** If the module process unexpectedly terminates during the probation period (see the `probation` parameter in the module settings), the module enters the "Error" state.
9. **Process Termination:** If the module process unexpectedly terminates after the probation period, the module is restarted.

## Connecting to Modules

To connect to modules from PHP scripts and third-party applications, use the following parameters:

* **Host:** Module name (for example, `MySQL-5.7`). Case does not matter (`mysql-5.7` or `MYSQL-5.7` are also valid). You can add `.local` for compatibility with applications that require a domain name (for example, `mysql-5.7.local`).
* **Port:** Standard port of the module.
* **User:** Standard module user (if applicable).
* **Password:** No password (if applicable).

### Connection Examples

| Module | Host | Port | User | Password |
|---|---|---|---|---|
| MySQL-5.7 | `MySQL-5.7`, `mysql-5.7`, `mysql-5.7.local` | 3306 | `root` | - |
| Memcached-1.6 | `Memcached-1.6` | 11211 | - | - |
| MongoDB-4.4 | `MongoDB-4.4` | 27017 | - | - |
| PostgreSQL-12 | `PostgreSQL-12` | 5432 | `postgres` | - |
| RabbitMQ-3.13 | `RabbitMQ-3.13` | 5672 | - | - |
| Redis-5.0 | `Redis-5.0` | 6379 | - | - |
| SMTP | `ospanel` (see `api_domain` option) | 25 | - | - |

**SMTP Server:**

* For the SMTP server to successfully process an email, the sent email must contain a `FROM` header.
* If the `FROM` header is missing, activate and fill in the `sendmail_from` variable in the `php.ini` file template.

**Important:**

* **Do not use internal module IP addresses:** Internal IP addresses are used only for internal module operation and are subject to change. They are not intended for connecting to modules.

### Recommendation

It is recommended to use **[DBeaver](https://dbeaver.io)** as a universal database manager. DBeaver supports various types of databases (MySQL, MariaDB, PostgreSQL, SQLite), is regularly updated, and works stably.

## PHP Extensions

Open Server Panel includes over 115 PHP extensions, which are disabled by default.

To enable an extension:

1. Uncomment the corresponding line in the PHP configuration file template (`php.ini`).
2. Restart the PHP module.

**PHPINFO:** [PHP 7.2](https://ospanel.io/phpinfo/php72.html) | [PHP 7.3](https://ospanel.io/phpinfo/php73.html) | [PHP 7.4](https://ospanel.io/phpinfo/php74.html) | [PHP 8.0](https://ospanel.io/phpinfo/php80.html) | [PHP 8.1](https://ospanel.io/phpinfo/php81.html) | [PHP 8.2](https://ospanel.io/phpinfo/php82.html) | [PHP 8.3](https://ospanel.io/phpinfo/php83.html)

**Note:** If an extension is not available for a particular version of PHP, it means that the extension developers do not provide, develop, or compile a Windows version for that version of PHP.

### Extension Compatibility

**Important:**

* **Do not change the order of extensions** in the `php.ini` file template. Extensions are connected in a certain order, depending on each other, and may not work if the activation order is changed.
* **Enable only the extensions you need.** Activate an extension only if it is really required by your projects.

| Extension | Dependency | Incompatibility |
|---|---|---|
| `blackfire` | **Caution!** The extension may cause a memory leak. | `ioncube`, `opcache`, `opencensus`, `pcov`, `xdebug`, `xhprof` |
| `crypto` | `openssl` | |
| `ev` | `openssl`, `sockets` | |
| `event` | `openssl`, `sockets` | |
| `exif` | `mbstring` | |
| `http` | `curl`, `intl`, `propro`, `psr`, `raphf`, `sockets` | |
| `http_message` | `psr` | |
| `ioncube` | | `blackfire`, `opencensus`, `pcov`, `xhprof`, `xdebug` |
| `libevent` | `sockets` | |
| `mailparse` | `mbstring` | |
| `memcached` | `igbinare` | |
| `oauth` | `curl` | |
| `opcache` | | `blackfire` <br> Enabling `xdebug` or `pcov` disables JIT compilation. |
| `opencensus` | | `blackfire`, `ioncube`, `pcov`, `xdebug`, `xhprof` |
| `pcov` | | `blackfire`, `ioncube`, `opencensus`, `xdebug`, `xhprof` |
| `phalcon` | `curl`, `fileinfo`, `gd2`, `gettext`, <br>`imagick`, `mbstring`, `openssl`, `pdo` | |
| `rdkafka` | | `simple_kafka_client` |
| `redis` | `igbinary` | |
| `simple_kafka_client` | | `rdkafka` |
| `solr` | `curl` | |
| `ssh2` | `openssl` | |
| `stomp` | `openssl` | |
| `xdebug` | | `blackfire`, `ioncube`, `opencensus`, `pcov`, `xhprof` |
| `xhprof` | | `blackfire`, `ioncube`, `opencensus`, `pcov`, `xdebug` |
| `yac` | | Simultaneous activation in multiple PHP modules is **not allowed**! |
| `yar` | `curl` | |

## Apache Modules

Open Server Panel uses Apache version 2.4.54 (VC15) for PHP 7.2-7.4 and Apache version 2.4.59 (VS17) for PHP 8.0-8.3. The distribution includes additional Apache modules listed in the table below.

| Module | Version | Link |
|---|---|---|
| `mod_antiloris` | 0.6.0 | [https://www.monshouwer.eu/download/mod_antiloris/](https://www.monshouwer.eu/download/mod_antiloris/) |
| `mod_apreq2` | 2.16 | [https://httpd.apache.org/apreq/docs/libapreq2/group__mod__apreq2.html](https://httpd.apache.org/apreq/docs/libapreq2/group__mod__apreq2.html) |
| `mod_authn_ntlm` | 1.0.8 | [https://github.com/YvesR/mod_authn_ntlm](https://github.com/YvesR/mod_authn_ntlm) |
| `mod_fcgid` | 2.3.10 | [https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html](https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html) |
| `mod_jk` | 1.2.46 (PHP 7.2-7.4)<br> 1.2.48 (PHP 8.0-8.3) | [https://tomcat.apache.org/connectors-doc/reference/apache.html](https://tomcat.apache.org/connectors-doc/reference/apache.html) |
| `mod_limitipconn` | 0.24 | [https://dominia.org/djao/limitipconn2.html](https://dominia.org/djao/limitipconn2.html) |
| `mod_log_dbd` | 1.0.6 | [https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/](https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/) |
| `mod_log_rotate` | 1.00a (PHP 7.2-7.4)<br> 1.0.2 (PHP 8.0-8.3) | [https://github.com/JBlond/mod_log_rotate](https://github.com/JBlond/mod_log_rotate) |
| `mod_maxminddb` | 1.1.0 (PHP 7.3-7.4)<br> 1.2.0 (PHP 8.0-8.3) | [https://github.com/maxmind/mod_maxminddb](https://github.com/maxmind/mod_maxminddb) |
| `mod_perl` | 2.0.12 | [https://perl.apache.org](https://perl.apache.org) |
| `mod_vhost_dbd` | 1.0.6 | [https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/](https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/) |
| `mod_view` | 2.2 | |
| `mod_watch` | 4.3P | [https://github.com/pld-linux/apache-mod_watch](https://github.com/pld-linux/apache-mod_watch) |
| `mod_xsendfile` | 1.0-P1 | [https://tn123.org/mod_xsendfile/](https://tn123.org/mod_xsendfile/) |

## Nginx Modules

The following Nginx modules have been added to the Open Server Panel distribution, which are not available in the original Nginx distribution:

* `brotli_module`
* `fancyindex_module`
* `http_geoip_module`
* `http_geoip2_module`
* `http_image_filter_module`
* `poll_module`
* `stream_geoip_module`
* `stream_realip_module`
* `stream_ssl_preread_module`


Program setup
------------
Program and module settings (global options) are set in the file `.\config\program.ini`.

**Attention!** To apply the changes, you need to restart the program.

### Section `[main]` ###
The section contains the main settings of the program.
| Parameter | Description |
| :---: | :--- |
| `api_domain` | The local domain of the API and web interface.<br>If a VPN/proxy is used in the browser, then an exception for this domain must be set in the VPN/proxy settings.<br><br>Default value: `ospanel` |
| `api_ip` | IPv4 address of the API and web interface. If a VPN/proxy is used in the browser, then an exception must be set for this IP in the VPN/proxy settings.<br><br>Default value: `127.127.127.127` |
| `api_port` | API and Web interface port. The program will not be able to run if such a port is already in use.<br><br>Default value: `80` |
| `clear_dns_cache` | Clear the DNS system cache when changing the HOSTS file (`on`/`off`). Disable this option only if you have manually made changes to the HOST file, cleared the DNS cache and no longer plan to make changes to the program and modules settings. You can also disable this option if you use a single domain — localhost.<br><br>Default value: `on` |
| `lang` | The language of the program. As a value, use the name of any language file from the directory `.\system\lang`.<br><br>You can use the value `auto` (default), in this case the system language will be used (if there is such a language file). |
| `log_max_filesize` | Maximum log size (`0` — disables the limit). The option sets limits for the following logs: program, api and mail server. If the size of any log exceeds the specified one, then the file of such a log will be automatically recreated.<br><br>The following designations are acceptable: `B` — bytes, `K` — kilobytes, `M` — megabytes, `G` — gigabytes, `T` — terabytes. To force the logs to be cleared at each start, set the value to `1` (`B` bytes are applied to numbers without symbols). |
| `projects_search_depth` | Project search depth. The program may slow down if you increase this value and the directories listed in `projects_search_path` contain many subdirectories.<br><br>Default value: `3` |
| `projects_search_path` | Directories where projects are searched. Use the `;` symbol to specify multiple directories. In the process of traversing subdirectories, the program skips subdirectories named `node_modules` and `vendor`.<br><br>Default value: `{root_dir}\home` |
| `task_scheduler` | Enable/disable the built-in task scheduler.<br><br>Default value: `on` |
| `terminal_ansi_fix` | Activation of support for ANSI color management codes in the console (`on`/`off`/`auto`). By default, the value `auto` is used:<br><br>- The fix is applied only to systems based on Windows 7, Windows 8, Windows 10 up to version 1903 (inclusive) and is not applied to newer versions of Windows, because they already have support for ANSI codes.<br>- The fix does not apply to some advanced terminal emulators, such as Windows Terminal. |
| `update_check` | Enable update checking (Internet connection required)<br><br>Default value: `on` |
| `use_hosts_file` | Use the HOSTS file (`on`/`off`).<br><br>If you are in an organization with strict access control to the HOSTS file, then you need to pre-configure all the modules and projects that you are going to work with, then contact the organization's administrator with a request to unlock the HOSTS file and fix its status after launching the Open Server Panel (while the program and the necessary modules are running). After the organization administrator commits changes to the HOSTS file, the option can be disabled. Never turn off `use_hosts_file` if you are not sure what you are doing.<br><br>Default value: `on` |
| `use_win_terminal` | Enable the use of Windows Terminal. Windows Terminal must be normally installed in the system and correctly detected by the system environment.<br><br>In new versions of Windows, the Windows Terminal application can replace cmd.exe and register yourself in the system variable `%COMSPEC%`. For the program to work correctly, leave this option enabled if, regardless of the settings of this option, you always have Windows Terminal open.<br><br>**Important!** If you have new Windows Terminal instances open instead of tabs, go to its settings [Options→Launch] and set the value of the `New instance behavior` option = `Attach to the last used window`.<br><br>Default value: `off` |

### Section `[menu]` ###

The section contains the settings of the program menu.

| Parameter | Description |
| :---: | :--- |
| `do_not_group_single_item` | Do not group lists of a single element (see `show_addons_in_groups`, `show_modules_in_groups` and `show_projects_in_groups`)<br><br>Default value: `on` |
| `show_icons` | Show icons in the program menu<br><br>Default value: `on` |
| `show_addons` | Show the add-on menu<br><br>Default value: `on` |
| `show_addons_in_groups` | Group add-ons in the menu<br><br>Default value: `on` |
| `show_addons_in_submenu` | Show the add-on menu in a separate submenu<br><br>Default value: `on` |
| `show_modules` | Show the module management menu<br><br>Default value: `on` |
| `show_modules_in_groups` | Group modules in the menu<br><br>Default value: `on` |
| `show_modules_in_submenu` | Display the menu of modules in a separate submenu.<br><br>Default value: `on` |
| `show_projects` | Show the project management menu<br><br>Default value: `on` |
| `show_projects_in_groups` | Use grouping by domain zone in the projects menu<br><br>Default value: `off` |
| `show_projects_in_submenu` | Display the menu of projects in a separate submenu.<br><br>Default value: `off` |
| `show_tray_icon` | Show the program icon. Disable this option if you are running the program in the [Windows Server Core environment](https://en.wikipedia.org/wiki/Server_Core) or plan to use the autorun type of the program that does not require a Windows user login (Windows Task Scheduler -> Startup when the computer boots).<br><br>Default value: `on` |
| `show_hr_after_addons` | Show the line after the add-ons menu<br><br>Default value: `on` |
| `show_hr_after_modules` | Show the line after the module menu<br><br>Default value: `on` |
| `show_hr_after_projects` | Show the line after the project menu<br><br>Default value: `on` |

### Section `[projects]` ###
The section contains global project settings. They are used if no other value is set in the project settings. These values can be overridden in the project settings file, see the file `<project>\.osp\project.ini`.

For more information about the parameters of this section, see [Setting up projects](https://github.com/OSPanel/OpenServerPanel/wiki#setting-up-projects).

### Section `[modules]` ###
The section contains global module settings. They are used if the auto value is specified in the module settings (by default). These values can be redefined in the module settings file, see the file `.\config\<module_name>\<profile_name>\settings.ini`.

For more information about the parameters of this section, see the section [Configuring modules](https://github.com/OSPanel/OpenServerPanel/wiki#configuring-modules).

### Section `[smtp]` ###
The section contains settings for the built-in SMTP server.

| Variable | Description |
| :---: | :--- |
| `open_email_after_saving` | Open email messages after they are saved (you must have an email client installed, such as Microsoft Outlook).<br><br>Use this option with caution if you are testing email campaigns locally.<br><br>Default value: `off` |
| `saved_email_extension` | File extension for saved email messages<br><br>Default value: `.eml` |
| `smtp_port` | Port of the built-in mail server<br><br>Default value: `25` |
| `smtp_server` | Enable/disable built-in SMTP server<br><br>Default value: `on` |

### Section `[environment]` ###
The section contains global module environment variables.<br><br>For any module, these variables can be redefined/deleted in its settings file `.\config\<module_name>\<profile_name>\settings.ini`.<br><br>To remove a variable from the environment, set an empty value or use a special filter (see `allowed_env_vars`).

The following template variables are available:

| Variable | Description |
| :---: | :--- |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |
| `{terminal_codepage}` | Console encoding (see `terminal_codepage`) |
| `{time_zone}` | Time zone in Etc/GMT format (see `time_zone`) |

In addition to template variables, you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Default_values), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%` etc.

Setting up projects
------------
The project settings are set in the file `<project>\.osp\project.ini`. If the project directory contains not one, but several domains or subdomains, then add a new section with the domain or subdomain name and its settings to this file.

**Attention!** To apply the changes, restart the program and, if necessary, clear the DNS cache in the browser.

When changing the PHP, Nginx or Node version of the project engine using the program menu, all necessary restarts and initializations are performed automatically and restarting the program is not required in this case.

**Important!** Browsers running on the Chromium engine (Chrome, Edge, Vivaldi, Yandex Browser, etc.) do not see local domains with IPv6 addresses in the absence of IPv6 access to the global Internet. To work with such domains, use the Firefox browser, or refuse to use IPv6 addresses for PHP/Nginx modules and domains.

**Important!** If you use a VPN or proxy, then local domains may not be available in your browser. To access local domains, you need to add all local domains to the exceptions of your VPN client.

**Important!** Never create domains whose names match the name of the module or add-on, this will disrupt the operation of the affected modules or add-ons.

**Important!** Do not use `localhost` as the domain name. If it is still necessary, then set the value `127.0.0.1` as the `ip`.

### Section `[domain_name]` ###

The section contains the main project settings, all parameters of this section are optional. Internationalized domain names can be specified in both the regular and Punycode representation. It is forbidden to specify an IP address as a domain name, and if you need direct access to the domain by IP, then the IP address can be specified as an alias (see `aliases`).

| Parameter | Description |
| :---: | :--- |
| `aliases` | Domain aliases (separated by a space). If an alias does not contain a dot `.`, then it is considered a subdomain and will be supplemented with a domain name, for example: `www->www.test.local`. You can also specify other domains as an alias, for example, when you need to use the old domain after moving the site to a new one.<br><br>**Important!** Do not use `*` as a wildcard! Aliases like `*.example.local` are not supported in Windows and will not be processed by the program.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: `www` |
| `enabled` | Enabling/disabling domain usage<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: `on` |
| `environment` | A list of add-ons and modules (separated by a space), among which they join the project environment when activated by the `osp project <DOMAIN>` command. The default value is `System`, which allows you to use the programs installed on the system, for example git.exe or ssh.exe. Disable `System` only if there is a conflict with the software installed in the system when working with the project environment in the console. The environments of the modules specified in `php_engine`, `nginx_engine` and `node_engine` are always connected and do not require additional indication here.<br><br>If the parameter is not specified, the global value from the main program settings is used. The default value is `System`.<br><br>The value `System` is unique and represents the original Windows system environment. |
| `ip` | IP address of the domain. You can specify multiple IP (separated by a space) and IP in IPv6 format. If you specify multiple IP addresses, then when updating the HOSTS file the domain will be assigned the first specified IP. Do not assign the same IP address to domains with different values of `php_engine` or `nginx_engine`.<br><br>You can use an empty value, in which case the IP address will be assigned automatically.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: (empty) |
| `nginx_engine` | The Nginx engine. The specified engine will be used as a web server for this domain.<br><br>If the parameter is set, then make sure that you have selected the FCGI PHP module as the PHP engine. Choose a regular PHP module (not FCGI) if you plan to use Nginx as a proxy server for Apache. If the parameter is set, but such an Nginx module does not exist (is not installed), then the domain is ignored.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: (empty) |
| `node_engine` | The Node.js engine. The specified engine will be used to run Node applications of this domain. The required version of Node.js must first be installed using the NVM add-on.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: (empty) |
| `php_engine` | The PHP engine. The specified engine will be used to process all PHP files of this domain. If the PHP module does not exist (is not installed), then such a domain is ignored.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: (empty) |
| `project_dir` | The root directory of the project used by the command `osp project <DOMAIN>`. <br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: `{base_dir}` |
| `project_url` | The URL that will be clicked when opening the project in the browser. Basically, this option is used to clarify the URL of the CMS administration panel so that when you open a project, you immediately get to where you need to go.<br><br>Default value: `https://{host_decoded}` |
| `public_dir` | The public catalog of the project. Template variables can be used.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: `{base_dir}` |
| `ssl` | Enabling/disabling the use of SSL. If SSL is disabled, then working with the domain over HTTPS will be impossible.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: `on` |
| `ssl_cert_file` | Certificate file. Template variables can be used.<br><br>Default value: automatically generated certificate |
| `ssl_key_file` | Key file. Template variables can be used.<br><br>Default value: automatically generated key |
| `start_command` | The command to launch the project. For example: `nodemon app.js`<br><br>By default, the encoding 65001 (UTF-8) is used during command execution, it can be changed with the command `chcp <ENCODING>`.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: (empty) |
| `terminal_codepage` | The encoding of the console when working with the project environment (for example, 65001 or 1251). If the parameter is not specified, the encoding specified for the PHP module environment will be used.<br><br>If the parameter is not specified, the global value from the main program settings is used. Default value: (empty) |

The following template variables are available:

| Variable | Description |
| :---: | :--- |
| `{base_dir}` | The root directory of the project (the location of the service directory .osp) |
| `{host}` | Domain name (Punycode format is used for internationalized domains) |
| `{host_decoded}` | Domain display name (Punycode format is not used for internationalized domains) |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |

### Manual configuration ###

By default, the Open Server Panel uses a universal domain configuration, for Apache modules this configuration is set using a macro in the httpd.conf template, and for Nginx modules in the virtual_*_host.conf files, which are located in the conf folder of the module.

**Method 1 (configuration addition)**

To create your own domain configuration inside an automatically configured block `<VirtualHost>` (Apache) or `Server{}` (Nginx), follow these steps:

1. Create a directory `<project>\.osp\Apache` or `<project>\.osp\Nginx` and in it create a file `<domain_name>.conf` with the name of the domain whose configuration you are going to add.<br>For example: `<project>\.osp\Apache\example.local.conf`<br>For internationalized domains, the Punycode format should be used in the file name!
2. Add entries describing the domain configuration to the created file.
3. Restart the program.

This is the recommended method that allows you to use your own domain configuration without having to configure the basic host parameters in detail. When creating a configuration in this way, keep in mind that you are already inside the `<VirtualHost>` (Apache) or `Server{}` (Nginx) block, and all the main host parameters are already automatically set.

**Method 2 (configuration replacement)**

To create your own block `<VirtualHost>` (Apache) or `Server{}` (Nginx), follow these steps:

1. Create a directory `<project>\.osp\Apache` or `<project>\.osp\Nginx` and in it create a file `<domain_name>.conf` with the name of the domain whose configuration you are going to replace with your own.<br>For example: `<project>\.osp\Apache\example.local.conf`<br>For internationalized domains, the Punycode format should be used in the file name!
2. Add the `<VirtualHost>` (Apache) or `Server{}` (Nginx) block describing the domain configuration in its entirety to the created file.
3. Add the necessary service blocks "Listen ..." to the httpd.conf template if your project uses non-standard IP addresses.
4. Restart the program.

This is not a recommended way to create your own domain configuration. It involves creating a domain configuration from scratch and requires advanced Apache/Nginx and Open Server Panel configuration skills from the user.

### Other features ###

In the catalog `.osp` of your project, you can create a subdirectory `.osp\bin` and place your service routines in it. This directory will be added to the PATH variable when the project environment is activated by the `project ...` command. The base and public directory of the project are added to the PATH variable when the project environment is activated by the `project' command...`always.

The project can complement the menu and language constants of the program. You can study an example of such use using the example of the full-example.local project, which is available by default after installing the Open Server Panel.

For some routines, you may need to customize the project environment variables. To do this, you can create and use the `.osp\env.ini` file. An example of filling it out:

```
[full-example.local]

ANY_VALUE = SOMETHING
```

Menu settings
------------

Using the program menu, you can perform some of the basic settings (selecting the PHP version, selecting a profile, etc.) and commands (restarting modules, launching shell, etc.).

**Attention!** Along with changing the current PHP version of the domain or the current settings profile of the module, the affected modules are automatically initialized or restarted using the menu! Keep this in mind if any long-term operation is being performed on the server at the time of changing the settings.

The menu configuration is located in the file `.\config\menu.ini`, you can also create additional menu items there. To create a new menu item, add a new section with the name of the item and its settings to this file. To apply the changes, you need to restart the program.

### Section `[ID]` ###
The section contains the settings of the menu item, all the parameters of this section are optional. Any unique value must be set as the section ID. The menu items are sorted in the same order as the sections describing them in the `.\config\menu.ini` file.

**Important!** Do not use the same IDs in the names of sections, this will lead to incorrect operation of the menu!

| Parameter | Description |
| :---: | :--- |
| `caption` | The text of the menu item. You can use language constants in the text, for example: `{lang_xxx}`.<br><br>Default value: (empty) |
| `category` | The category of the menu item. You can use language constants in the category name, for example: `{lang_xxx}`. Along with the category, you can specify a subcategory with a nesting level of no more than one, for example: `My Bookmarks\Work`. If the category is not specified, the item will be created at the root of the menu.<br><br>You can also use special values as a category: `projects`, `modules`, `addons` and `projects\<domain name>`, `modules\<module_name>`, `addons\<addon_name>`. In the first case, the item will be added to the menu of actions on projects, modules or add-ons, and in the second there, but only for a specific project, module or add-on.<br><br>Default value: (empty) |
| `command` | The command that will be executed when this menu item is selected. If the command is not specified, the menu item will be ignored.<br><br>Default value: (empty) |
| `enabled` | Display this menu item or not.<br><br>Default value: `on` |
| `hide` | Hide the window of the called application.<br><br>The option affects only the called subroutine and does not affect new processes created by the called subroutine in any way.<br><br>Default value: `off` |
| `hr_after` | Horizontal separator under the menu item.<br><br>Default value: `off` |
| `hr_before` | Horizontal separator in front of the menu item.<br><br>Default value: `off` |
| `icon` | The name of the icon from the Font Awesome Free (Solid/Regular/Brands) set<br><br>Default value: (empty) |
| `need_category` | Show the menu item only for those modules or addons that correspond to a given category (MySQL, PHP, etc.), do not confuse it with the category of the menu item. This option only works for the `modules`, `addons`, `modules\<module_name>`, `addons\<addon_name>` menu categories.<br><br>Default value: (empty) |
| `need_module_shell` | Show the menu item only when the presence of the shell/cli shell of the module designated in the parent menu item, corresponds to the value of the option. This option only works for the `modules` or `modules\<module_name>` categories.<br><br>Default value: (empty)<br>Acceptable values: `on` `off` |
| `need_state` | Show the menu item only when the module indicated in the parent menu item is in the desired state. This option only works for the `modules` or `modules\<module_name>` categories.<br><br>Default value: (empty)<br>Acceptable values: `on` `off` |
| `need_start_command` | Show the menu item only when the project settings have a command to launch it (see `start_command`). This option only works for the `projects` or `projects\<domain name>` categories.<br><br>Default value: (empty)<br>Acceptable values: `on` `off` |
| `need_use_win_terminal` | Show the menu item only when the `use_win_terminal` option in the program settings is in the desired state.<br><br>Default value: (empty)<br>Acceptable values: `on` `off` |
| `work_directory` | The working directory where the command will be executed (see `command`).<br><br>**Attention!** During execution of some commands (for example, `osp project ...`) the current directory may change and not match the starting working directory, which is specified in the `work_directory`.<br><br>Default value: `{root_dir}` |

The following template variables are available for the `command` and `work_directory` parameters:

| Variable | Description |
| :---: | :--- |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |
| `{web_panel_url}` | URL of the web interface |
| **Special variables** | Available only when the section name starts with `projects` or `projects\<domain_name>` |
| `{base_dir}` | Project base dir |
| `{host}` | Domain name (Punycode format is used for internationalized domains) |
| `{host_decoded}` | Domain display name (Punycode format is not used for internationalized domains) |
| `{nginx_engine}` | Project Nginx engine |
| `{node_engine}` | Project Node engine |
| `{php_engine}` | Project PHP engine |
| `{project_dir}` | The root directory of the project |
| `{project_url}` | Project URL |
| `{public_dir}` | Project public directory |
| `{start_command}` | Project start command (if configured) |
| `{terminal_codepage}` | Console encoding (see `terminal_codepage`) |
| **Special variables** | Available only for categories `addons` or `addons\<addon_name>` |
| `{addon_name}` | Add-on name |
| `{terminal_codepage}` | Console encoding (see `terminal_codepage`) |
| **Special variables** | Available only for the categories `modules` or `modules\<module_name>` |
| `{ip}` | IP address of the module |
| `{log_level}` | Value of the error logging level |
| `{module_name}` | Module name |
| `{port}` | Module port |
| `{profile_name}` | Name of the current module settings profile |
| `{query_log_level}` | The value of the query logging level |
| `{shell_command}` | The command to run the shell/cli of the module shell (if configured) |
| `{terminal_codepage}` | Console encoding (see `terminal_codepage`) |
| `{time_zone}` | Time zone |

In addition to template variables for the `command` and `work_directory` parameters you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Default_values), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%` etc.

### Usage examples ###

```
[21]

caption              = Open in PhpStorm
category             = projects
command              = "%COMSPEC%" /c "osp project {host_decoded} & start "" "C:\Program Files\JetBrains\PhpStorm 2018.2\bin\phpstorm64.exe" "{project_dir}""
hide                 = on
icon                 = code

[22]

caption              = Google
category             = My Bookmarks\Search
command              = "%COMSPEC%" /c "start "" "https://google.com""
hide                 = on
icon                 = bookmark
```

Options: `/c` — run Command and then terminate, `/k` — run Command and then remain open, at the CMD prompt.

Configuring modules
------------
The settings of any of the modules in the Open Server Panel are set in the file `.\config\<module name>\<profile name>\settings.ini`. By default, the `default` profile is used. You can change the active profile of the module using the program menu.<br><br>A backup copy of the original settings and the original module configuration files is stored in the `.\modules\<module name>\ospanel_data\default`. A backup copy of the original module data files (if the module is supplied with initial data) is located in the directory `.\modules\<module name>\ospanel_data\default_data`. In the future, all this data will be used in the control panel of the program for the function of restoring the original configuration of the module.

You can create additional module settings profiles yourself. To create a new profile, for example `MyProfile`, it is enough to create a copy of any existing profile of the selected module, for example by copying the directory of the original profile `.\config\<module_name>\Default` to `.\config\<module_name>\MyProfile`. If the module works with data in the `.\data` directory, then you will need to create a directory with data for the new profile, for example by copying the directory of the original profile `.\data\<module_name>\Default` to `.\data\<module_name>\MyProfile`. Instead of copying an existing profile, you can also use the original module settings and data storage (`.\modules\<module_name>\ospanel_data\default` and`.\modules\<module_name>\ospanel_data\default_data` respectively).

**Attention!** To apply the changes to the module settings, you must restart the Open Server Panel. To apply changes to the module configuration templates, it is enough to restart or reinitialize it.
<br><br>**Important!** Do not edit the module's basic settings file `.\config\<module_name>\module.ini`. The process of working with it is fully automated and does not require user intervention.

### Section `[main]` ###
The section contains the basic settings of the module, all parameters of this section are optional.

| Parameter | Description |
| :---: | :--- |
| `ip` | IP address of the module. You can specify multiple IP (separated by a space) and IP in IPv6 format in cases when the module supports it. If you specify multiple IP addresses, then when updating the HOSTS file the first specified IP will be used as the IP for the module name. The IP setting is ignored for DNS modules. |
| `port` | Module port. The port setting is ignored for modules of the PHP, Nginx and DNS classes. |
| `clean_directories` | Directories to be cleaned before starting the module (separated by a space). For example: cache, temporary files, and the like. Template variables can be used. |
| `log_directory` | A directory for storing the module's own logs. If the directory does not exist, it will be created during the module startup. Template variables can be used. |
| `log_level_values` | Available logging levels (takes different values and is not supported by all modules) |
| `log_level` | Logging level (must be equal to any value from `log_level_values`) |
| `query_log_values` | Available query logging levels (takes different values and is not supported by all modules) |
| `query_log_level` | Query logging level (must be equal to any value from `query_log_values`) |
| `shell_command` | The command to launch the SHELL shell or the CLI interface of the module. Template variables can be used. |
| `ssl_auto_cert` | Automatic generation and use of SSL certificate files. The value of the option is always `off` if no IP address is set for the module. The domain and IP address(s) of the module are registered in the certificate.<br><br>If your browser does not use the Windows Certificate Store (for example, Firefox browser), then you need to import it into the browser yourself (for Firefox: Settings->Certificates->View certificates...-> "Certificate Authorities" tab->Import...) the root certificate of the program: `data\ssl\root\cert.crt`. Do not forget to do a similar import after each re-creation of the root certificate with the command `osp cacert init`.<br><br>**Important!** If this option is disabled, you will need to reconfigure the module configs yourself (disable SSL or specify your keys and certificates), otherwise the module may stop running or work correctly. |
| `start_command` | The command to start the module. Template variables can be used. |
| `start_directory` | The module startup directory (the directory must exist). Template variables can be used. |
| `work_directories` | Directories required for the module to work (separated by a space). If the directory does not exist, it will be created during the module startup. Template variables can be used. |
| `used_addons_environment` | A list of add-ons (separated by a space) whose environments, if any, are transparently attached to the module environment. Keep in mind that the information indicators in the console do not report such additional environments that are used by the module. Do not use this option if you do not clearly understand exactly what you are doing. |
| `allowed_system_env_vars` | List of Windows environment variables (separated by a space) transmitted to the module environment. The white list of variables is necessary to filter the working environment of modules from the environment of similar software installed in the system.<br><br>Make changes to this list only if you know exactly what you are doing, because this may disrupt the normal operation of the modules.<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used. |
| `log_max_filesize` | Maximum log size (`0` — disables the limit). If the size of any log exceeds the specified one, its log file will be recreated when the module is started again.<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used.<br><br>The following designations are acceptable: `B` — bytes, `K` — kilobytes, `M` — megabytes, `G` — gigabytes, `T` — terabytes. To force the logs to be cleared at each start, set the value to `1` (`B` bytes are applied to numbers without symbols). |
| `log_write_title` | Add a header to the module log at each startup (`on`/`off`). It is useful for visual differentiation of work sessions if automatic clearing of the module log is not used.<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used. |
| `max_probation_fails` | The maximum number of consecutive (consecutive) failures of the trial period, after which the module will enter the "Error" state (see probation).<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used. |
| `max_shutdown_time` | Maximum module shutdown time (`0` — disables the limit). If the workflow of the module did not have time to complete its work within the specified time, then upon completion of the wait, it will be forcibly stopped (terminated). It is unacceptable to set the value to less than 30 seconds. (a lower value other than zero will not be used by the program).<br><br>You should not set this limit if you do not know exactly what you are doing, because premature forced shutdown of the module workflow can lead to various problems (database corruption, incomplete logging, etc.).<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used.<br><br>It is permissible to use the following notation: `s` — seconds, `m` — minutes, `h` — hours, `d` — days (`s` — seconds are applied to numbers without notation). |
| `probation` | The time of checking the module's operability (trial period). The countdown starts from the moment the module workflow is successfully started.<br><br>If, during the trial period, the module workflow unexpectedly terminated its work, it will not be automatically restarted and the module will enter the "Error" state, waiting for additional actions from the user (for example, correcting configuration files). The "Error" status will also be set if the process being started could not start at the system level.<br><br>The value `0` completely disables the trial period, in case of an unexpected shutdown, the process will always restart automatically, in case of a cyclic failure — indefinitely. It is not recommended to set the value to `0` or to set the verification period too short (less than 30 seconds).<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used.<br><br>It is permissible to use the following notation: `s` — seconds, `m` — minutes, `h` — hours, `d` — days (`s` — seconds are applied to numbers without notation). |
| `silent_mode` | Quiet operation mode (`on`/`off`). Pop-up error messages generated by the Windows Error Reporting service or the module itself are not displayed in this mode. Disable this mode only when you need to deal with problems in the module, the rest of the time it should be constantly on.<br><br>You can use the value `auto`, in this case the global value from the main program settings will be used. |
| `terminal_codepage` | Encoding of the console when working with the module environment. You can use special values `system` (system encoding) or `auto` (global value from the main program settings).<br><br>If you set an empty value or do not set it at all, then the encoding in the console will not change when the module environment or its SHELL shell is activated (the current active encoding is used). |
| `time_zone` | Time zone (time zone). As the value of this parameter, you must specify the time zone in the Etc/GMT format (for example: `Etc/GMT-3`). You can use special values `system` (system time zone) or `auto` (global value from the main program settings).<br><br>**Attention!** The Etc/GMT format differs from UTC in reverse order, for example: `Etc/GMT-3`=`UTC/GMT+3`=`UTC+03:00`=`Europe/Moscow`. |

The following template variables are available:

| Variable | Description |
| :---: | :--- |
| `{module_name}` | Module name |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |

The following template variables are also available for the `cmd` and `shell` parameters of the `[main]` section (if the parameters of the same name are set in the same section):

| Variable | Description |
| :---: | :--- |
| `{ip}` | IP address(s) of the module |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Request logging level |
| `{terminal_codepage}` | Console encoding |
| `{time_zone}` | Time zone in Etc/GMT format |

In addition to template variables, you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Default_values), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%` etc.

### Section `[environment]` ###
The section is used to set/redefine module environment variables (supported variables depend on the module). To remove a variable from the environment, set an empty value.

The following template variables are available:

| Variable | Description |
| :---: | :--- |
| `{module_name}` | Module name |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |

The following template variables are also available if the parameters of the same name are set in the `[main]` section:

| Variable | Description |
| :---: | :--- |
| `{ip}` | IP address(s) of the module |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Request logging level |
| `{terminal_codepage}` | Console encoding |
| `{time_zone}` | Time zone in Etc/GMT format |

In addition to template variables, you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Default_values), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%` etc.

### Section `[file_name]` ###
Sections of this type describe working with templates of configuration files and with templates of other service files of the module (the number of sections is not limited). The templates are located in the directory `.\config\<module_name>\<profile_name>\templates`. During the initialization of the module, the templates described in such sections are converted into temporary working files that are necessary for the module to work.

| Parameter | Required | Description |
| :---: | :---: | :--- |
| `comment` | yes | A comment character to use in the configuration file. |
| `destination` | yes | Destination file. This is a temporary file, it is recreated every time the module is initialized and cannot be edited. |
| `enabled` | no | Enabling/disabling the use of this configuration file. Set the value to `off` if this file is temporarily not required for the module to work (by silence `on`). |
| `encoding` | no | Encoding of the configuration file (by default `UTF8`).<br>Valid values are `UTF8`, `ANSI`, `ASCII`. |
| `directory_separator` | yes | The separator character used in the names of paths to the necessary resources. |
| `source_dir` | no | Directory to search for the source template file. If the directory is not specified (by default), then the template file is searched in the `.\config\<module_name>\<profile_name>\templates` directory. |

The following template variables are available:

| Variable | Description |
| :---: | :--- |
| `{module_name}` | Module name |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |

In addition to template variables, you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Default_values), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%` etc.

In the source code of template files described in similar sections, you can use the following template variables:

| Variable | Description |
| :---: | :--- |
| `{module_name}` | Module name |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | The root directory of the program (full path) |
| `{root_drive}` | Root directory disk |
| `{root_path}` | The path to the root directory of the program |
| **Special variables** | Available only if specified in the `[main]` section of the module settings file |
| `{ip}` | IP address(s) of the module |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Request logging level |
| `{shell_command}` | Command to run shell/cli module shell |
| `{terminal_codepage}` | Console encoding |
| `{time_zone}` | Time zone in Etc/GMT format |
| **Service variables** | Only for module writing specialists |
| `{apache_hosts}` | The host configuration block for Apache |
| `{api_domain}` | API domain |
| `{cmd_api_url}` | URL for accessing the API via the command line interface |
| `{environment}` | Module environment generation block (Batch script format) |
| `{lang_N}` | A text string with the number (N) from the language file (currently used language) |
| `{nginx_hosts}` | The host configuration block for Nginx |
| `{osp_version}` | Program version |
| `{osp_version_datetime}` | Release date of the version (compilation date) |
| `{web_api_url}` | URL for accessing the API via the web interface |
| `{web_panel_url}` | URL of the web interface |
| `{windows_environment}` | Windows environment (original, formed at the time of the program launch) |

### Section `[services]` ###
This section describes the configuration of system services required by the module. The section is used only to check the status of Windows services before starting the module, the configuration does not affect the actual state of the services themselves in any way and does not control the services.

Example of filling (service name = its required state):

```
[services]

Dhcp     = on
EMDMgmt  = off
SysMain  = on
```

How to create modules
------------

Before creating your first module, let's look at its intended structure. The minimum file structure of any module looks like this:

    .
    ├── data
    │   └── <new_module_name>         # Module data storage (optional directory)
    └── modules
        └── <new_module_name>         # The main directory of the module
            └── ospanel_data          # Service files (source files of settings and configs)
                ├── default           # Directory of the initial profile (source)
                │   ├── settings.ini  # Module settings file
                │   └── templates     # Directory for placing templates
                ├── default_data      # Directory with initial profile data (if required)
                ├── module.dat        # Descriptive module file
                ├── menu.ini          # The file with the module menu settings (additional items)
                └── lang              # Directory for placing language files (English.ini, Russian.ini, etc.)

Now you can create your own module using the above example directory structure.

Language files can be placed in the directory `.\modules\<new_module_name>\ospanel_data\lang` and should contain only module constants in the `[main]` section. If your module will include language files, be sure to use a unique prefix in the name of all constants inside such files, for example: `mymod_...`.

An additional module menu (if necessary) is specified in the file `.\modules\<newmodule name>\ospanel_data\menu.ini`. The IDs of the sections with settings in this file must be unique and not match the IDs from the main menu settings file `.\config\menu.ini`. When generating an ID, it is recommended to use a unique prefix equal to the module name.

The settings file `settings.ini` must be created in the directory `.\modules\<new_module_name>\ospanel_data\default`, and the configuration file templates must be placed in the directory `.\modules\<new_module_name>\ospanel_data\default\templates`. Place the initial data, if any (for example databases), in the directory `.\modules\<new_module_name>\ospanel_data\default_data`.

**Important!** Never use directories `.\modules\<new_module_name>\ospanel_data\default` and `.\modules\<new_module_name>\ospanel_data\default_data` for everyday work, because it won't have any effect. These directories are the repository of the original profile and are no longer used by the program. In the future, they will be used to restore the original profile when resetting the module settings.

You also need to create and fill in a descriptive module file `.\modules\<new_module_name>\ospanel_data\module.dat`. The file format is similar to the format of .ini files, in it you need to create a section `[main]` with the following parameters:

| Variable | Description |
| :---: | :--- |
| `architecture` | Module architecture: `x64` or `x86` |
| `category` | Module category (you can use categories of other modules or come up with your own) |
| `fast_start` | Quick start of the module (without waiting for the process console to initialize) |
| `fast_stop` | Quick stop of the module (forced closing of the process) |
| `ipv6_support` | IPv6 support: `yes` or `no` |
| `ip_separator` | The sign of the IP address separator in the module configs (if multiple IP addresses are supported) |
| `kill_names` | A list of processes to be forcibly closed when the module cannot stop them on its own (for example: `epmd.exe test.exe`) |
| `license` | Link to the module license |
| `license_type` | Module license designation |
| `min_windows_ver` | The minimum version of Windows supported by the module (see the list of versions below) |
| `timestamp` | Timestamp of the release date/time of this version of the module |
| `version` | Module version |

When filling in the value of the variable `min_windows_ver`, follow the following table:

| Version number | Traditional designation |
| :---: | :--- |
| `6.1.7601` | Windows 7 SP1 |
| `6.2.9200` | Windows 8 |
| `6.3.9600` | Windows 8.1 |
| `10.0.10240` | Windows 10 1507 |
| `10.0.10586` | Windows 10 1511 |
| `10.0.14393` | Windows 10 1607 |
| `10.0.15063` | Windows 10 1703 |
| `10.0.16299` | Windows 10 1709 |
| `10.0.17134` | Windows 10 1803 |
| `10.0.17763` | Windows 10 1809 |
| `10.0.18362` | Windows 10 1903 |
| `10.0.18363` | Windows 10 1909 |
| `10.0.19041` | Windows 10 2004 |
| `10.0.19042` | Windows 10 20H2 |
| `10.0.19043` | Windows 10 21H1 |
| `10.0.19044` | Windows 10 21H2 |
| `10.0.19045` | Windows 10 22H2 |
| `10.0.22000` | Windows 11 21H2 |
| `10.0.22621` | Windows 11 22H2 |

When everything is ready, create the `.\config\<new_module_name>\default` directory and copy the contents of the `.\modules\<new_module_name>\ospanel_data\default` directory there. If your module has initial data, then create the `.\data\<new_module_name>\default` directory and copy the contents of the `.\modules\<new_module_name>\ospanel_data\default_data` directory there. Now you can restart the program so that it sees the module you created.