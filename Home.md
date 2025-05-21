## Introduction

Open Server Panel is a powerful alternative to [WAMP](https://en.wikipedia.org/wiki/WAMP) stacks like Xampp, Wampserver, Laravel Herd, EasyPHP, Vertrigo, and similar solutions. This application runs on the Windows operating system, supports Apache and Nginx as web servers, and provides the ability to run various versions of PHP, MySQL, PostgreSQL, MongoDB, and other popular modules. If you have experience with similar software, mastering Open Server Panel will be straightforward.

The application can be used in both stationary and portable modes. In portable mode, you can freely move the program folder across the disk or copy it to another computer. However, note that on older versions of Windows, full portability may be limited (due to the 255-character path limit). The package includes the [System Preparation Tool](https://github.com/OSPanel/SysPrepTool), designed to prepare Windows for working with Open Server Panel. It requires administrator rights to run.

## Key Features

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

## System Requirements

For Open Server Panel to function properly, the following is required:

| Component | Requirements |
|---|---|
| Operating System | Windows 10 (version 1607 or later), Windows Server 2016 or later.<br>32-bit systems are not supported.<br>Versions for Linux and MacOS are not available. |
| Hardware Resources | At least 4 GB of RAM and 15 GB of free disk space. |
| Required Software | MSVC++ 2005-2022 Redistributable Packages (x86/x64, included). |
| File System | NTFS (compressed volumes and network drives are not supported). |

> [!NOTE]
> With limited RAM (less than 3 GB), it may be necessary to limit the number of modules running simultaneously. On low-performance computers, it is recommended to run no more than one module of each type at a time.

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
    │       └── ospanel_data      # Service files (settings and configs)
    ├── bin                       # Common executable files
    ├── config                    # Settings
    │   └── <module_name>         # Module settings
    │       ├── default           # Default profile directory
    │       │   ├── templates     # Configuration templates
    │       │   └── settings.ini  # Module settings for the Default profile
    │       └── module.ini        # Basic module settings (on/off + profile name)
    ├── data                      # Data storage (databases, etc.)
    ├── home                      # User projects (domains)
    ├── licenses                  # Licenses for third-party components
    ├── logs                      # Log files
    │   └── domains               # Project logs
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

2. **Running the Installer:**
    * It is recommended to install Open Server Panel to the root of a drive (for example, `C:\OSPanel`).
    * **Allowed Characters in the Directory Path:** `A-Za-z0-9-+\_.\:`
    * **Portable Installation:** Choose this option only if you plan to use Open Server Panel on different computers and are installing it on a portable drive. In other cases, standard installation is recommended.

3. **Running the System Preparation Tool:**
    * After the installation is complete, run the **System Preparation Tool**. This utility requires administrator rights to run.
    * **Exceptions:** Running the **System Preparation Tool** is not required if you are only installing missing modules, and the same version of Open Server Panel is already installed.

4. **VPN/Proxy Configuration:**
   * **Exceptions:** Add the subnets `127.0.0.0/8`, `127.127.127.0/24`, and `127.127.126.0/24` to the exception list of your VPN/proxy service.
   * **WARP 1.1.1.1:** If you are using Cloudflare WARP, you must also add these subnets to the exception list, as WARP routes all requests through its proxy. Without proper exception settings, utility tools will not be able to interact correctly with the Open Server Panel, resulting in connection errors.
   * **Browsers:** You also need to configure exceptions for local subnets in the proxy/VPN extension settings of your browsers. If you are using browser-based VPNs or proxies, make sure to add the same exceptions there.
   * **DNS-over-HTTPS/TLS:** Modern browsers often use secure DNS providers (DoH, DoT), such as Cloudflare, Google, or Firefox Trusted Recursive Resolver. These services may block access to local Open Server Panel domains. You should disable DNS-over-HTTPS/TLS in your browser settings or add exceptions for local domains when working with Open Server Panel.

5. **Configuring the Firewall/Antivirus:**
    * **Exceptions:** Add the Open Server Panel directory to your firewall/antivirus exceptions.
    * **Protecting the [HOSTS](https://en.wikipedia.org/wiki/Hosts_(file)) File:** If your firewall/antivirus protects the HOSTS file and ignores programs added to exceptions, disable this feature.
    * **Traffic Monitoring:** Disable the traffic monitoring or interception feature in your firewall/antivirus. Such actions by security software can slow down work with local projects, cause issues with SSL certificates, and lead to other unexpected errors.

### Impact of antivirus on program performance

If the program is not added to the antivirus's trusted applications list, the antivirus may:

1. **Scan the program every time it is launched:**
   - The antivirus will check the program's executable files (e.g., `.exe`) for malicious code.

2. **Scan files used by the program:**
   - The antivirus will analyze any files the program opens or creates (e.g., project files, configuration files, temporary files, etc.) to prevent potential threats.

3. **Slow down the program's performance:**
   - Continuous real-time file scanning can significantly reduce performance, especially if the program frequently interacts with a large number of files or performs intensive read/write operations.

4. **Block certain actions:**
   - If the program interacts with the network, the antivirus may monitor its network requests. This can sometimes cause conflicts, such as SSL certificate issues or slower connections. For example, there have been cases where Composer stopped working due to an antivirus substituting the certificate.

To avoid performance issues and conflicts, it is recommended to add the program to the antivirus's exceptions (trusted applications) list.

### First Launch

> [!CAUTION]
> Running Open Server Panel with administrator rights is **not recommended**. This can pose a potential security risk and is not a requirement for the program to work.

1. **Launching the Program:**
    * Launch Open Server Panel from the Start menu or manually by running the `.\bin\ospanel.exe` file (for portable installation).
    * Make sure the Open Server Panel icon appears in the Windows [notification area](https://en.wikipedia.org/wiki/Notification_area).

2. **Analyzing Launch Errors (if necessary):**
    * If the program fails to start, check its log.
    * **Common Web Server Errors:**
        * `Address already in use (#10048 in listen: Bind)`: The specified IP address and port are already in use by another application. Change the IP/port settings in the Open Server Panel configuration or in the settings of the conflicting application.
        * `Permission denied (#10013 in listen: Bind)`: Permission to use the specified IP address and port is denied. Configure the system firewall to allow Open Server Panel network access.
        * `cURL (system\bin\curl.exe) failed to establish a connection with the program's API`: Configure the system firewall to allow the utilities included in the software package to access the Open Server Panel API and the Internet.

3. **Launching the CLI Interface:**
    * Open the CLI interface: **Menu** -> **Command Line Interface**.
    * **Error** `The system cannot write to the specified device`: Change the console font to one compatible with UTF-8 encoding (for example, Consolas) and restart the CLI interface.
    * **Checking Logs:** Run the command `osp log general` in the CLI interface to check for errors or warnings in the program log.

4. **Initializing the Root CA Certificate (if necessary):**
    * If the root CA certificate was not created during installation, run the command `osp cacert init` in the CLI interface.

5. **Preparing the System (if necessary):**
    * If the **System Preparation Tool** was not run during installation, run it using the command `osp sysprep` in the CLI interface.
    * **Important:** After completing the system preparation, be sure to restart your computer.

> [!IMPORTANT]
> Open Server Panel will not work correctly without first preparing the system using the System Preparation Tool. Learn more about the utility's functions [here](https://github.com/OSPanel/SystemPreparationTool?tab=readme-ov-file#system-preparation-tool).

**Done!**

You have successfully launched Open Server Panel for the first time! After installation, several test projects are available for you to use. To get them running, follow these steps:

1. In the program menu, select the PHP version for each project.
2. Enable the selected modules.

**Important:** Note that all modules are disabled by default.

### Installing Additional Modules

To install additional modules, run the Open Server Panel installer again, deselect all components, and select only the necessary modules.

### Using the Portable Version on Another Computer

When using the portable version of Open Server Panel on another computer, you need to install the root SSL certificate and prepare the system on that computer. To do this, launch the CLI interface and run the commands `osp cacert init` and `osp sysprep`.

## Creating Projects

### Example of creating a project

1. **Create the project root directory:**
   In the `home` folder, create the project's root directory, for example, `home\example.local`.
   Inside it, create a `.osp` subdirectory for project settings and, if needed, a `public` subdirectory for storing your project files.

2. **Create the configuration file:**
   In the `home\example.local\.osp` directory, create a `project.ini` file with the following content:

   ```ini
   [domain_name]

   public_dir = {base_dir}\public
   php_engine = PHP-7.2
   ```

   Replace `domain_name` with your desired project domain name and `PHP-7.2` with the preferred PHP version.

   If multiple projects are located in the same root folder, you can add multiple configuration blocks in a single file `project.ini`.

### Choosing the Server Configuration

After restarting Open Server Panel, you can select the desired PHP and Nginx versions for your projects through the program menu.

**Web Server Organization Options:**

* **Apache + PHP:** Select only the PHP module for your project.
* **Nginx + Apache + PHP:** Select the Nginx and PHP modules for your project. In this configuration, Nginx acts as a proxy server.
* **Nginx + PHP-FCGI:** Select the Nginx and PHP-FCGI modules for your project.
* **Nginx Only (without PHP):** Select only the Nginx module for your project.

**Important:**

* Your project (domain) cannot be named `auto`. This name is reserved for system commands.
* To access the domain in a browser, you need to enable the corresponding PHP engine and/or Nginx engine.
* Enable other modules required for your project to work.
* PHP modules without the `FCGI` prefix are composite modules `Apache + PHP` and are named as such for ease of selection in the console.

### Importing the Root SSL Certificate

If your browser does not use the Windows certificate store (for example, Firefox), manually import the Open Server Panel root certificate:

1. **Firefox:** **Settings** -> **Privacy & Security** -> **Certificates** -> **View Certificates...** -> **Authorities** tab -> **Import...**
2. **Path to the Certificate:** `data\ssl\root\cert.crt`
3. Restart the browser.

> [!IMPORTANT]
> Repeat the certificate import after each regeneration of the root certificate using the command `osp cacert init`.

### Additional Information

* Detailed information about project configuration is available [here](https://github.com/OSPanel/OpenServerPanel/wiki#project-configuration).
* Examples of domains available by default after installing Open Server Panel can be found in the `home` directory.

## Working in the Console

### Choosing the Console

Open Server Panel uses `CMD.exe` (the standard Windows command-line interpreter) by default. The console is selected through the program settings.

> [!TIP]
> For a more convenient and modern experience, it is recommended to install and use **[Windows Terminal](https://github.com/microsoft/terminal)**. Windows Terminal is a new application for working with the command line that supports various shells, including Command Prompt, PowerShell, and WSL.

**Important:**

* **PowerShell is not supported.** Do not use PowerShell to work with Open Server Panel.
* When using Windows Terminal, choose the **"Command Prompt"** profile, not **"Windows PowerShell"**.

### Management (CLI)

```
Usage: osp <command> [<arguments>]

Environment management:

add     <MODULE|ADDON>      Merge the environment of the module/addon with the current environment
info                        Show information about current environment
project <DOMAIN>   [start]  Activate project environment and go to its root directory
                            Use [start] to launch the project (if configured)
                            Don't specify any arguments to launch the project selector
                            Use "auto" domain to determine the project by the current directory
reset   [init]              Reset current console environment (original system environment)
                            Use [init] to initialize the command line interface
use     <MODULE|ADDON>      Apply the environment of the specified module or addon
                            When the module is disabled, some functions (utilities, commands,
                            database operations) may be unavailable!

Module management:

init    <MODULE> [PROFILE]  Reload module settings and recreate temporary files (configs)
                            If necessary, specify a new active settings profile for the module
                            This command is not available for modules in active state!
                            Apply the module environment again (command "use" or "add"), if it
                            is currently active, and the settings or settings profile has changed!
off     <MODULE>            Disable module
on      <MODULE> [PROFILE]  Enable module (if necessary, specify a new active profile)
restart <MODULE> [PROFILE]  Restart module (if necessary, specify a new active profile)
shell   <MODULE>            Launch shell or module command line interface (if available)
status  <MODULE>            Show information about module status

Node.js management:

node    install <N>         Install Node.js version. Version number <N> options:
                            - specific version number
                            - "latest" for the latest version
                            - "lts" for the latest LTS version
                            After installation, use commands "osp use Node-x.x.x" or
                            "osp add Node-x.x.x" with the full version number
node    list   [available]  Show list of installed Node.js versions
                            Use flag [available] to view available Node.js versions
node    uninstall <N>       Uninstall previously installed Node.js version

Other commands:

addons                      Show information about addons
cacert  <init|show|deinit>  Generate and install|show|remove root certificate (CA)
                            When installing a new one, all old root certificates will be removed
                            Restart your browser to apply the new root certificate
convert <DOMAIN>            Convert domain name from/to Punycode
exit                        Terminate the program (current environment will be reset)
log     <PATTERN> [N]       Show logs by file path filter (last N lines)
                            Use regular expression to select displayed logs
                            Show all PHP-8.0 module logs: osp log php-8\.0
                            Show all domain access logs: osp log domains\\(.+)_access
                            Show all program logs: osp log "\\(general|api|scheduler)"
                            Show all available logs (last 15 lines): osp log . 15
modules                     Show information about modules
projects                    Show information about projects
status                      Show status of all systems (tasks, domains, addons, and modules)
sysprep [silent|ssd]        Launch System Preparation Tool
                            Add [silent] to run system preparation in silent mode
                            Flag [ssd] is similar to [silent] (but with optimization for SSD)
                            Silent mode preparation is performed automatically, progress
                            is not displayed. After completion, the system will be restarted!
tasks                       Show information about scheduler tasks
version                     Show program version information

Usage examples:

osp exit & ospanel          Restarting program
osp use PostgreSQL-9.6      Application in the PostgreSQL-9.6 module environment console
osp on PHP-8.1 myprofile    Enabling PHP-8.1 module with changing settings profile to MyProfile
osp restart mysql-8.0       Restarting MySQL-8.0 module (module name is accepted in any case)
osp reset & osp add bind    Combining system environment with Bind environment

Available utilities:

aria2c                      Utility for downloading files via HTTP(S), (S)FTP and BitTorrent prot.
bat                         Cat (linux) clone with syntax highlighting and Git integration
brotli                      Open source lossless data compression utility
curl                        Command line tool for transferring data with URLs
dust                        Utility similar to du (linux), but more intuitive and understandable!
fd                          Simple and fast utility for finding entries in the file system
gzip                        Utility for compressing/restoring files using the Deflate algorithm
jq                          Lightweight and flexible command-line JSON processor
mmdbinspect                 Tool for searching records in one or more .mmdb databases
sass                        Dart Sass — popular SASS/SCSS file compiler
sd                          Intuitive program for finding and replacing text in files
wget                        Non-interactive console program for downloading files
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

> [!NOTE]
> Only use the `all` argument if you are absolutely sure of your actions.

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

1. **System Environment Filtering:** Environment variables that are not listed in the allowed variables in the program or module settings are removed from the system environment.  
2. **Adding Variables:** Additional variables specified in the program or module settings are added to the filtered environment.

### Module Environment Management

* **Pre-Configured Environment:** All Open Server Panel modules have a ready-to-use environment that can be activated with the `osp use ...` command.
* **Quick Launch of shell/cli:** To launch the shell/cli shell of a module, use the `osp shell ...` command. No activation or attachment of the module environment is required.

### Changing the Environment

The current environment is always displayed in the console window title (or tab name), for example: `PHP-8.0 + MySQL-5.7 | Open Server Panel`.

* **Combining Environments:** Modules of different types can be combined into one environment using the `osp add ...` command.
* **Variable Name Conflicts:** If variables with the same name exist in different environments, the final variable value is taken from the environment of the module that was connected last (except for the `PATH` variable, whose values are combined).
* **Switching Between Projects:** To switch between projects in the console, use the `osp project ...` command, which activates the project environment (PHP/Nginx/Node + modules and add-ons specified by the `environment` option in the `project.ini` file) and navigates to its root directory (see `project_dir`).

> [!NOTE]
> PHP modules are combined (except for modules with the `FCGI` prefix) and include Apache and PHP.

### Enabling Multiple Modules

To run multiple modules simultaneously, use the `osp on` command for each module:

```
osp on Redis-7.0
osp on MySQL-5.7
osp on PHP-7.4
```

> [!IMPORTANT]
> For correct setting of the path to the temporary files directory (variables `TMP` and `TEMP`), connect the most important module last.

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
* **Configuring the Launch Command:** Specify the application launch command in the project settings using the `start_command` parameter.
* **Example:** `start_command = nodemon app.js`

> [!TIP]
> For convenient application launching, use [nodemon](https://nodemon.io). An example of using `nodemon` can be found [here](https://www.digitalocean.com/community/tutorials/workflow-nodemon).

> [!IMPORTANT]
> When working with NVM, pay attention only to error messages.
> Ignore NVM advice on using `nvm ...` commands - they are not available in Open Server Panel.
> This NVM implementation is due to the fact that the original NVM does not support the simultaneous use of multiple versions of Node.js.

## Task Scheduler

The built-in task scheduler works similarly to the [Cron](https://en.wikipedia.org/wiki/Cron) daemon in Unix systems. Scheduler tasks are described in the `<project>\.osp\tasks.ini` file.

> [!IMPORTANT]
> To apply changes to the `tasks.ini` file, you must restart Open Server Panel.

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

Launch Node App         = * * * * * 1 * "%COMSPEC%" /c "osp project {host} start"
Backup                  = */5 * * * * * * "%COMSPEC%" /c "tar -czf {base_dir}\.osp\backup\{host_decoded}.tar.gz -C {public_dir} *"
Laravel Schedule        = * * * * * * * "%COMSPEC%" /c "osp project {host} & php artisan schedule:run"

[forum.example.local]

Call cron.php via HTTPS = */30 * * * * * 0 wget --secure-protocol=TLSv1_2 -q --no-cache https://{host}/cron.php -O nul
Call cron.php from PHP  = 0-59/2 * * * * * * "%COMSPEC%" /c "osp project {host} & php -f cron.php"
Backup                  = */5 * * * * 1 * "%COMSPEC%" /c "tar -czf {base_dir}\.osp\backup\{host_decoded}.tar.gz -C {public_dir} *"
```

**Example of a task with saving output to a file:**

```ini
[my-project.loc]

Test Task               = * * * * * * * "%COMSPEC%" /c "osp project {host} & php -f {base_dir}\script.php >> {base_dir}\log.txt"
```

In this example, the task will run every minute and execute the `script.php` script using the PHP engine selected for the project. The result of the script execution will be written to the `log.txt` file.

The task name is required.

## Working with Modules

### Basic Principles

* **Modules are disabled by default:** Before you start, enable the modules you need.
* **Parallel operation:** Modules can be launched in parallel without conflicts.
* **Isolated environment:** Each module runs in its own isolated environment, which prevents conflicts with other software.
* **Support for modules of the same type:** You can run multiple versions of the same module simultaneously (for example, MySQL 5.5 and MySQL 8.0).
* **Local IP addresses:** By default, all modules are configured to use only local IP addresses (except for the DNS and Mail category modules).
* **Standard ports and credentials:** Standard ports and logins are used. There are no default passwords or restrictions. These settings can be changed.

**Important:**

* **PostgreSQL and UAC:** Launching PostgreSQL modules is not possible when User Account Control (UAC) is disabled or when Open Server Panel is run with administrator rights.
* **Security:** Running Open Server Panel on public IP addresses without additional protection is **extremely dangerous**. This can lead to unauthorized access to your computer, up to and including complete control over the system and data loss.

**Security recommendations:**

* **Strong passwords:** Set strong passwords for all users whenever possible.
* **Access restriction:** Configure firewall rules, allowing access to modules only from trusted IP addresses.

### Additional Features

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
| MySQL-5.7 | `MySQL-5.7`, `mysql-5.7`, `mysql-5.7.local` | `3306` | `root` | - |
| Memcached-1.6 | `Memcached-1.6` | `11211` | - | - |
| MongoDB-4.4 | `MongoDB-4.4` | `27017` | - | - |
| PostgreSQL-12 | `PostgreSQL-12` | `5432` | `postgres` | - |
| RabbitMQ-3.13 | `RabbitMQ-3.13` | `5672` | - | - |
| Redis-5.0 | `Redis-5.0` | `6379` | - | - |
| SMTP | `127.0.0.1` | `25` | - | - |

**SMTP Server:**

* For the SMTP server to successfully process an email, the sent email must contain a `FROM` header.
* If the `FROM` header is missing, activate and fill in the `sendmail_from` variable in the `php.ini` file template.

> [!CAUTION]
> Do not use internal module IP addresses! Internal IP addresses are used only for internal module operation and are subject to change. They are not intended for connecting to modules.

> [!TIP]
> It is recommended to use **[DBeaver](https://dbeaver.io)** as a universal database manager. DBeaver supports various types of databases (MySQL, MariaDB, PostgreSQL, SQLite), is regularly updated, and works stably.

## PHP Extensions

Open Server Panel includes over 115 PHP extensions, which are disabled by default.

To enable an extension:

1. Uncomment the corresponding line in the PHP configuration file template (`php.ini`).
2. Restart the PHP module.

**PHPINFO:** [PHP 7.2](https://ospanel.io/phpinfo/php-7.2.html) | [PHP 7.3](https://ospanel.io/phpinfo/php-7.3.html) | [PHP 7.4](https://ospanel.io/phpinfo/php-7.4.html) | [PHP 8.0](https://ospanel.io/phpinfo/php-8.0.html) | [PHP 8.1](https://ospanel.io/phpinfo/php-8.1.html) | [PHP 8.2](https://ospanel.io/phpinfo/php-8.2.html) | [PHP 8.3](https://ospanel.io/phpinfo/php-8.3.html) | [PHP 8.4](https://ospanel.io/phpinfo/php-8.4.html)

> [!NOTE]
> If an extension is not available for a particular version of PHP, it means that the extension developers do not provide, develop, or compile a Windows version for that version of PHP.

### Extension Compatibility

> [!CAUTION]
> Do not change the order of extensions in the `php.ini` file template. Extensions are connected in a certain order, depending on each other, and may not work if the activation order is changed.

Don't enable all PHP extensions at once - only activate those that your websites actually need. This provides two advantages:

1. Less chance of extensions conflicting with each other
2. The program will run faster and use less computer memory

For example, if your site doesn't work with Redis NoSQL databases, you don't need to enable the redis extension.

| Extension | Dependency | Incompatibility |
|---|---|---|
| `blackfire` | **Caution!** The extension may cause a memory leak. | `ioncube`, `opcache`, `opencensus`, `pcov`, `xdebug`, `xhprof` |
| `crypto` | `openssl` | |
| `ev` | `openssl`, `sockets` | |
| `event` | `openssl`, `sockets` | |
| `exif` | `mbstring` | |
| `http` | `curl`, `intl`, `propro`, `psr`, `raphf`, `sockets` | |
| `http_message` | `psr` | |
| `ioncube` | **Caution!** The extension may cause PHP to malfunction. | `blackfire`, `opencensus`, `pcov`, `xhprof`, `xdebug` |
| `libevent` | `sockets` | |
| `mailparse` | `mbstring` | |
| `memcached` | `igbinare` | |
| `oauth` | `curl` | |
| `opcache` | | `blackfire` <br>Enabling `xdebug` or `pcov` disables JIT compilation. |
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

Open Server Panel uses Apache version 2.4.54 (VC15) for PHP 7.2-7.4 and Apache version 2.4.63 (VS17) for PHP 8.0-8.4. The distribution includes additional Apache modules listed in the table below.

| Module | Version | Link |
|---|---|---|
| `mod_antiloris` | 0.6.0 | [https://www.monshouwer.eu/download/mod_antiloris/](https://www.monshouwer.eu/download/mod_antiloris/) |
| `mod_apreq2` | 2.16 | [https://httpd.apache.org/apreq/docs/libapreq2/group__mod__apreq2.html](https://httpd.apache.org/apreq/docs/libapreq2/group__mod__apreq2.html) |
| `mod_authn_ntlm` | 1.0.8 | [https://github.com/YvesR/mod_authn_ntlm](https://github.com/YvesR/mod_authn_ntlm) |
| `mod_fcgid` | 2.3.10 | [https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html](https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html) |
| `mod_jk` | 1.2.46 (PHP 7.2-7.4)<br>1.2.50 (PHP 8.0-8.4) | [https://tomcat.apache.org/connectors-doc/reference/apache.html](https://tomcat.apache.org/connectors-doc/reference/apache.html) |
| `mod_limitipconn` | 0.24 | [https://dominia.org/djao/limitipconn2.html](https://dominia.org/djao/limitipconn2.html) |
| `mod_log_dbd` | 1.0.6 | [https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/](https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/) |
| `mod_log_rotate` | 1.00a (PHP 7.2-7.4)<br>1.0.2 (PHP 8.0-8.4) | [https://github.com/JBlond/mod_log_rotate](https://github.com/JBlond/mod_log_rotate) |
| `mod_maxminddb` | 1.1.0 (PHP 7.3-7.4)<br>1.2.0 (PHP 8.0-8.4) | [https://github.com/maxmind/mod_maxminddb](https://github.com/maxmind/mod_maxminddb) |
| `mod_perl` | 2.0.12 | [https://perl.apache.org](https://perl.apache.org) |
| `mod_vhost_dbd` | 1.0.6 | [https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/](https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/) |
| `mod_view` | 2.2 | |
| `mod_watch` | 4.3 | [https://github.com/pld-linux/apache-mod_watch](https://github.com/pld-linux/apache-mod_watch) |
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

## Project configuration

### Configuration file

Project settings are stored in the `<project>\.osp\project.ini` file.

* **Multiple domains/subdomains:** If a project contains multiple domains or subdomains, add a separate section for each in the `project.ini` file.

**Important:**

* **Applying changes:** Restart Open Server Panel to apply changes. If necessary, clear your browser's DNS cache.
* **Switching PHP/Nginx/Node.js versions:** Restarting Open Server Panel is not required when changing the PHP, Nginx, or Node.js version through the program menu. All necessary restarts and initializations are performed automatically.
* **Chromium-based browsers and IPv6:** Chromium-based browsers (Chrome, Edge, Vivaldi, Yandex.Browser, etc.) cannot see local domains with IPv6 addresses without IPv6 internet access. To work with such domains, use Firefox or disable IPv6 for PHP/Nginx modules and domains.
* **VPN and proxy:** Local domains may be unavailable when using VPN or proxy. Add all local domains to VPN/proxy exceptions.
* **Name conflicts:** Do not create domains with names that match the names of modules or add-ons. Your project (domain) cannot be named `auto`. This name is reserved for system commands.
* **`localhost`:** Do not use `localhost` as a domain name. If this is absolutely necessary, specify `127.0.0.1` as the domain's `ip`.

### Section `[domain_name]`

This section contains the main project settings. All parameters are optional.

* **Internationalized domains:** Both regular and Punycode representations are allowed.
* **IP addresses as domain names:** Using an IP address as a domain name is prohibited. For direct access to the domain via IP, please refer to the instructions below.

| Parameter | Description |
|---|---|
| `aliases` | Domain aliases (space-separated).**Other domains:** You can use other domains as aliases (for example, when moving a site to a new domain).<br>**Important:** Aliases of the form `*.example.local` are not supported by the HOSTS file in Windows. Do not use `*` as a wildcard without activating a DNS module (Bind or Unbound) and properly configuring the domain zone.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** `www.{host}` |
| `backend_ip` | The IP address used to connect to the backend server.<br>**Inheritance:** If not specified, the global value from the main settings of Open Server Panel is used.<br>**Default value:** (empty) |
| `backend_port` | The port number used to connect to the backend.<br>**Inheritance:** If not specified, the global value from the main settings of Open Server Panel is used.<br>**Default value:** `3000` |
| `backend_enabled` | Enable/disable proxying to the backend (`on`/`off`). Automatically forwards all incoming project traffic (HTTP and HTTPS) to the backend server. Useful for testing or development when the frontend and backend are separated.<br>**Inheritance:** If not specified, the global value from the main settings of Open Server Panel is used.<br>**Default value:** `off` |
| `category` | Project category in the program menu.<br>**Hidden category:** A special category `hidden` is available for service resources - projects in this category are not displayed in the main menu. This is convenient for placing administrative tools such as phpMyAdmin. |
| `enabled` | Enable/disable the project (`on`/`off`).<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** `on` |
| `environment` | A list of add-ons and modules (space-separated), whose environments are appended to the project environment when it is activated with the `osp project <DOMAIN>` command.<br>**`System`:** Allows you to use programs installed on the system (for example, `git.exe` or `ssh.exe`).<br>**PHP/Nginx/Node.js modules:** The environments of these modules are always connected (if set for the domain) and do not need to be specified in this parameter.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |
| `http_port` | Port for HTTP protocol.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** `80` |
| `https_port` | Port for HTTPS protocol.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** `443`  |
| `ip` | IP address of the domain.<br>**Multiple IP addresses:** You can specify multiple IP addresses (space-separated) and use IPv6. When updating the HOSTS file, the first specified IP will be assigned to the domain.<br>**Important:** Do not assign the same IP address to domains with different values for `php_engine` or `nginx_engine`.<br>**Automatic assignment:** Leave the value blank for automatic IP address assignment.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |
| `nginx_engine` | The Nginx engine used as a web server for this domain.<br>**FCGI:** When using `nginx_engine`, select the FCGI PHP module.<br>**Proxy server:** Select a regular PHP module (not FCGI) if Nginx is used as a proxy server for Apache.<br>**Non-existent module:** If the specified Nginx module is not installed, the domain will be ignored.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |
| `node_engine` | The Node.js engine used to run Node.js applications for this domain.<br>**Node.js installation:** First install the required version of Node.js using the NVM add-on.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |
| `php_engine` | The PHP engine used to process PHP files for this domain.<br>**Non-existent module:** If the specified PHP module is not installed, the domain will be ignored.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |
| `project_dir` | The project's root directory, used by the `osp project <DOMAIN>` command. Template variables can be used.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Allowed characters:** `A-Za-z0-9-+_.\:`<br>**Default value:** `{base_dir}` |
| `project_url` | The URL opened when selecting the **Open project in browser** item in the Open Server Panel menu. Template variables can be used.<br>**Admin panel:** Use this parameter to specify the URL of the CMS admin panel.<br>**Default value:** `https://{host_decoded}` |
| `public_dir` | The project's public directory. Template variables can be used.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Allowed characters:** `A-Za-z0-9-+_.\:`<br>**Default value:** `{base_dir}` |
| `ssl` | Enable/disable SSL (`on`/`off`). If SSL is disabled, working with the domain over HTTPS will not be possible.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** `on` |
| `ssl_cert_file` | Certificate file. Template variables can be used.<br>**Allowed characters:** `A-Za-z0-9-+_.\:`<br>**Default value:** automatically generated certificate |
| `ssl_key_file` | Key file. Template variables can be used.<br>**Allowed characters:** `A-Za-z0-9-+_.\:`<br>**Default value:** automatically generated key |
| `start_command` | Project start command (for example, `nodemon app.js`). Template variables can be used.<br>**Encoding:** By default, encoding 65001 (UTF-8) is used. You can change the encoding with the command `chcp <CODEPAGE>`.<br>**Inheritance:** If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |
| `terminal_codepage` | Console codepage when working with the project environment (for example, `65001` or `1251`). If the parameter is not set locally and globally, the codepage set for the PHP module environment will be used.<br>**Inheritance:** If the parameter is not set locally, the global value from the main Open Server Panel settings is used.<br>**Default value:** (empty) |

#### Template variables

| Variable | Description |
|---|---|
| `{backend_ip}` | IP address for connecting to the Backend |
| `{backend_port}` | Port for connecting to the Backend |
| `{base_dir}` | Root directory of the project (where the `.osp` directory is located) |
| `{host}` | Domain name (Punycode is used for internationalized domains) |
| `{host_decoded}` | Visible domain name (without Punycode) |
| `{host_scheme}` | Project request scheme ("http" or "https", depends on the SSL parameter in project settings) |
| `{http_port}` | HTTP protocol port for project requests |
| `{https_port}` | HTTPS protocol port for project requests |
| `{nginx_engine}` | Nginx engine |
| `{node_engine}` | Node.js engine |
| `{php_engine}` | PHP engine |
| `{project_dir}` | Root directory of the project |
| `{public_dir}` | Public directory of the project |
| `{scheme_port}` | Project request port (":{http_port}" or ":{https_port}", depends on the SSL parameter in project settings).<br><br>If {http_port} or {https_port} has the standard value 80 or 443, then {scheme_port} will be empty. |
| `{root_dir}` | Root directory of Open Server Panel (full path) |
| `{root_drive}` | Root directory drive |
| `{root_path}` | Path to the root directory of Open Server Panel |
| `{terminal_codepage}` | Console encoding |

### **Domain Configuration with IP Address Access**

#### **Configuration Without Using a Router**

To enable domain access by IP address, follow these steps:

1. **Specify the IP address in the `ip` parameter** — this is the primary IP to which the domain will be linked.
2. **Add the IP address to the `aliases` list** — if you want your resource to be accessible directly by IP, add this IP as an alias.

**Configuration When Using a Router**

If your server is **inside a local network** behind a router:

- In the `ip` parameter, specify **the local static IP address of your computer** (for example, `192.168.1.100`).
- In the `aliases` parameter, add the **external static IP address** that your router received from your Internet Service Provider (e.g., `203.0.113.25`).
- Make sure that **port forwarding** is configured on your router -- at minimum HTTP (port 80) and HTTPS (port 443) — to the internal IP address of your machine. For more details on configuring port forwarding, refer to your router's manual.

> [!IMPORTANT]
> Using a dynamic external IP address (which may change) can result in service unavailability. It is recommended to use a static external IP or configure dynamic DNS (DDNS).

> [!TIP]
> To make the domains accessible by name, you need to manually add them to the HOSTS file on the remote computer(s), specifying the corresponding external IP address.

### Manual configuration setup

#### Universal configuration

Open Server Panel uses a universal domain configuration.

* **Apache:** Configuration is set using a macro in the `httpd.conf` template.
* **Nginx:** Configuration is defined in the `virtual_*_host.conf` templates.

#### Method 1. Configuration addition

To add your own domain configuration inside the automatically configured `<VirtualHost>` (Apache) or `Server{}` (Nginx) block:

1. **Create a directory and a file:** Create a `<project>\.osp\Apache` or `<project>\.osp\Nginx` directory and a `<domain_name>.conf` file in this directory.
    * **Example:** `<project>\.osp\Apache\example.local.conf`
    * **Punycode:** Use Punycode for internationalized domains.
2. **Add configuration:** Add the necessary directives to the created file.
3. **Restart Open Server Panel.**

> [!TIP]
> This method allows you to use your own configuration without having to configure the host parameters in detail. Keep in mind that you are already inside the `<VirtualHost>` (Apache) or `Server{}` (Nginx) block, and the main host parameters are already set.

#### Method 2. Configuration replacement

To create your own `<VirtualHost>` (Apache) or `Server{}` (Nginx) block:

1. **Create a directory and a file:** Create a `<project>\.osp\Apache` or `<project>\.osp\Nginx` directory and a `<domain_name>.conf` file in this directory.
    * **Example:** `<project>\.osp\Apache\example.local.conf`
    * **Punycode:** Use Punycode for internationalized domains.
2. **Add the configuration block:** Add the `<VirtualHost>` (Apache) or `Server{}` (Nginx) block with the full domain configuration to the created file.
3. **Restart Open Server Panel.**

> [!IMPORTANT]
> This method requires advanced knowledge of Apache/Nginx and Open Server Panel.

### Other features

* **Directory `.\osp\bin`:** Create a `.osp\bin` directory in the project directory to store utility scripts. This directory will be added to the `PATH` variable when activating the project environment. The project's base and public directories are always added to `PATH`.
* **Additional menu items and language constants:** A project can add items to the Open Server Panel menu and define its own language constants. You can find an example in the `full-example.local` project, available after installing Open Server Panel.

#### Setting environment variables

To configure project environment variables, create a `.osp\env.ini` file.

**Example:**

```ini
[full-example.local]
ANY_VALUE = SOMETHING
```

## Module configuration

The settings for each module are stored in the `.\config\<module_name>\<profile_name>\settings.ini` file.

Configuration templates for each module are stored in the `.\config\<module_name>\<profile_name>\templates` directory.

* **Default profile:** `default`.
* **Changing profile:** The active profile can be changed through the Open Server Panel menu.
* **Backups:**
    * Original settings and configuration files: `.\modules\<module_name>\ospanel_data\default`.
    * Original data files (if any): `.\modules\<module_name>\ospanel_data\default_data`.
    * **Future functionality:** These data will be used to restore the original module configuration in the control panel, so never use or modify the contents of the `.\modules\<module_name>\ospanel_data` directory.

**Important:**

* **Applying settings changes:** Restart Open Server Panel.
* **Applying changes to templates:** Restart or reinitialize the module.

### Section `[main]`

This section contains the main settings of the module. All parameters are optional.

| Parameter | Description |
|---|---|
| `additional_ssl_hosts` | A list of additional IP addresses and domain names to be included in the automatically generated SSL certificate. |
| `ignore_shutdown_all` | When this option is enabled, the module will ignore the shutdown-all command and continue running even after other modules are turned off. The setting does not affect the ability to individually disable a module or the disabling of all modules triggered via the console interface (in this case, all modules will be disabled). |
| `ip` | IP address of the module.<br>**Multiple IP addresses:** You can specify multiple IP addresses (space-separated) and use IPv6 if the module supports it. When updating the [HOSTS](https://en.wikipedia.org/wiki/Hosts_(file)) file, the first IP address specified will be used.<br>**DNS:** This parameter is ignored for DNS modules. |
| `port` | Port of the module.<br>**PHP/Nginx/DNS:** This parameter is ignored for PHP, Nginx, and DNS modules. |
| `clean_directories` | Directories to be cleared before starting the module (space-separated). For example: cache, temporary files, etc. Template variables can be used. |
| `log_directory` | Directory for storing module logs. Created automatically if it doesn't exist. Template variables can be used. |
| `log_level_values` | Available logging levels (not supported by all modules). |
| `log_level` | Logging level (value from `log_level_values`). |
| `query_log_values` | Available query logging levels (not supported by all modules). |
| `query_log_level` | Query logging level (value from `query_log_values`). |
| `shell_command` | Command to launch the module's shell/cli shell. Template variables can be used. |
| `ssl_auto_cert` | Automatic generation and use of SSL certificate (`on`/`off`).<br>**Disabling:**<br>- This parameter is always set to `off` if the module's IP address is not specified.<br>- When disabling this parameter, you must manually configure the module's SSL settings (disable SSL or specify your own keys and certificates).<br>- **Browsers without Windows Certificate Store (e.g., Firefox):** [Import](https://github.com/OSPanel/OpenServerPanel/wiki#importing-the-root-ssl-certificate) the Open Server Panel root certificate (`data\ssl\root\cert.crt`) into the browser. Repeat the import after each regeneration of the root certificate with the command `osp cacert init`. |
| `start_command` | Command to start the module. Template variables can be used. |
| `start_directory` | Module start directory (must exist). Template variables can be used. |
| `work_directories` | Directories required for the module to work (space-separated). Created automatically if they don't exist. Template variables can be used. |
| `used_addons_environment` | List of add-ons (space-separated) whose environments (if any) are appended to the module's environment. Information indicators in the console do not display these additional environments.<br>**Important:** Use this option only if you fully understand its purpose. |
| `allowed_system_env_vars` | List of Windows environment variables (space-separated) passed to the module's environment.<br>**Purpose:** Filtering the module's working environment from the environment of similar software installed on the system.<br>**Important:** Only modify this list if you fully understand the consequences.<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used. |
| `log_max_filesize` | Maximum log file size (0 — no limit).<br>**File recreation:** When the specified size is exceeded, the log file will be recreated on the next module startup.<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used.<br>**Units:** `B` (bytes), `K` (kilobytes), `M` (megabytes), `G` (gigabytes), `T` (terabytes).<br>**Log cleaning on startup:** Set the value to 1 (byte) to clear logs on every module startup. |
| `log_write_title` | Add a header to the log file each time the module is started (`on`/`off`). Useful for separating work sessions if automatic log cleaning is disabled.<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used. |
| `max_probation_fails` | Maximum number of consecutive (in a row) unsuccessful module starts (see `probation`), after which the module will go into the "Error" state.<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used. |
| `max_shutdown_time` | Maximum module shutdown time (0 — no limit).<br>**Forced shutdown:** If the module does not shut down within the specified time, it will be forcibly terminated.<br>**Minimum value:** 30 seconds.<br>**Important:** Do not set this limit without fully understanding the consequences. Premature termination of the module can lead to problems (data corruption, incomplete log writing, etc.).<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used.<br>**Units:** `s` (seconds), `m` (minutes), `h` (hours), `d` (days). |
| `probation` | Module health check time (probation period).<br>**Countdown start:** From the moment the module starts successfully.<br>**"Error" state:** If the module terminates unexpectedly during the probation period, it will not be restarted and will go into the "Error" state. This state is also set if the module cannot start at the system level.<br>**Disabling:** A value of 0 disables the probation period. The module will always be restarted on failure.<br>**Recommendations:** It is not recommended to set a value of 0 or a very short check period (less than 30 seconds).<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used.<br>**Units:** `s` (seconds), `m` (minutes), `h` (hours), `d` (days). |
| `silent_mode` | Silent mode (`on`/`off`). This mode disables pop-up error messages from the Windows Error Reporting service and the module itself.<br>**Disabling:** Only disable this mode to diagnose problems with the module.<br>**`auto` value (default):** The global value from the main Open Server Panel settings is used. |
| `terminal_codepage` | Console codepage when working with the module's environment.<br>**Special values:**<br>- `system`: System codepage.<br>- `auto`: Global value from the main Open Server Panel settings.<br>**Empty value:** The console codepage will not change when activating the module's environment or its shell/cli shell. |
| `time_zone` | Time zone in `Etc/GMT` format (for example, `Etc/GMT-3`).<br>**Special values:**<br>- `system`: System time zone.<br>- `auto`: Global value from the main Open Server Panel settings.<br>**Important:** The `Etc/GMT` format differs from UTC in reverse order (for example, `Etc/GMT-3` = `UTC/GMT+3` = `UTC+03:00` = `Europe/Moscow`). |

#### Template variables

The following template variables can be used in the `clean_directories`, `log_directory`, `shell_command`, `start_command`, `start_directory`, and `work_directories` parameters:

| Variable | Description |
|---|---|
| `{module_name}` | Module name |
| `{parent_module}` | Parent module (specified in the descriptor file) |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | Open Server Panel root directory (full path) |
| `{root_drive}` | Root directory drive |
| `{root_path}` | Path to Open Server Panel root directory |

The following variables are also available in the `shell_command` and `start_command` parameters if the corresponding parameters are set in the same section:

| Variable | Description |
|---|---|
| `{ip}` | Module IP address(es) |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Query logging level |
| `{terminal_codepage}` | Console codepage |
| `{time_zone}` | Time zone in `Etc/GMT` format |

In addition to template variables, you can use [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

### Section `[environment]`

In this section, you can set/override the module's environment variables (supported variables depend on the module).

* **Deleting a variable:** Set an empty value.

#### Template variables

| Variable | Description |
|---|---|
| `{module_name}` | Module name |
| `{parent_module}` | Parent module (specified in the descriptor file) |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | Open Server Panel root directory (full path) |
| `{root_drive}` | Root directory drive |
| `{root_path}` | Path to Open Server Panel root directory |

The following variables are also available if the corresponding parameters are set in the `[main]` section:

| Variable | Description |
|---|---|
| `{ip}` | Module IP address(es) |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Query logging level |
| `{terminal_codepage}` | Console codepage |
| `{time_zone}` | Time zone in `Etc/GMT` format |

In addition to template variables, you can use [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

### Section `[filename]`

Sections with this name describe working with configuration file templates and other module service files. The number of such sections is not limited.

* **Location of templates:** `.\config\<module_name>\<profile_name>\templates`.
* **Temporary files:** During module initialization, templates are converted into temporary working files.

| Parameter | Required | Description |
|---|---|---|
| `comment` | Yes | The comment character used in the configuration file. |
| `destination` | Yes | Path to the temporary file. This file is recreated every time the module is initialized and cannot be edited. |
| `enabled` | No | Enable/disable the use of this configuration file (`on`/`off`).<br>**`off` value:** The file is temporarily not used.<br>**Default value:** `on` |
| `encoding` | No | Configuration file encoding.<br>**Allowed values:** `UTF8`, `ANSI`, `ASCII`.<br>**Default value:** `UTF8` |
| `directory_separator` | Yes | The directory separator used in resource paths. |
| `source_dir` | No | Directory to search for the source template file.<br>**Default value:** `.\config\<module_name>\<profile_name>\templates` |

#### Template variables

The following template variables can be used in the `destination` and `source_dir` parameters:

| Variable | Description |
|---|---|
| `{module_name}` | Module name |
| `{parent_module}` | Parent module (specified in the descriptor file) |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | Open Server Panel root directory (full path) |
| `{root_drive}` | Root directory drive |
| `{root_path}` | Path to Open Server Panel root directory |

#### Template variables in template files

The following template variables can be used in template files:

| Variable | Description |
|---|---|
| `{module_name}` | Module name |
| `{profile_name}` | Name of the current module settings profile |
| `{root_dir}` | Open Server Panel root directory (full path) |
| `{root_drive}` | Root directory drive |
| `{root_path}` | Path to Open Server Panel root directory |
| **Special variables** |**(only if set in the `[main]` section)**|
| `{ip}` | Module IP address(es) |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Query logging level |
| `{shell_command}` | Command to launch the module's shell/cli shell |
| `{terminal_codepage}` | Console codepage |
| `{time_zone}` | Time zone in `Etc/GMT` format |
| **Service variables** |**(for module developers only)**|
| `{apache_hosts}` | Apache hosts configuration block |
| `{api_domain}` | API domain |
| `{cmd_api_url}` | API URL for the command line interface |
| `{environment}` | Module environment formation block (Batch script format) |
| `{lang_N}` | Text string with number N from the language file (current language) |
| `{nginx_hosts}` | Nginx hosts configuration block |
| `{osp_version}` | Open Server Panel version |
| `{osp_version_datetime}` | Version release date (compilation date) |
| `{parent_module}` | Parent module (specified in the descriptor file) |
| `{web_api_url}` | API URL for the web interface |
| `{web_panel_url}` | Web interface URL |
| `{windows_environment}` | Windows environment (original, formed when Open Server Panel starts) |

In addition to template variables, you can use [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%COMSPEC%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

### Section `[services]`

This section describes the system service configuration required by the module.

* **Purpose:** Checking the status of Windows services before starting the module.
* **Service management:** This section does not manage the state of services.

**Example:**

```ini
[services]
Dhcp     = on
EMDMgmt  = off
SysMain  = on
```

### Creating additional profiles

To create a new settings profile:

1. **Copy an existing profile:** Copy the directory of an existing profile (for example, `.\config\<module_name>\Default`) to a new directory (for example, `.\config\<module_name>\MyProfile`).
2. **Copy data (if any):** If the module uses data from the `.\data` directory, copy the data directory of the existing profile (for example, `.\data\<module_name>\Default`) to a new directory (for example, `.\data\<module_name>\MyProfile`).
3. **Using original settings and data:** Instead of copying an existing profile, you can use the original settings and data of the module from the `.\modules\<module_name>\ospanel_data\default` and `.\modules\<module_name>\ospanel_data\default_data` directories, respectively.
4. **Restart Open Server Panel.**

* **Allowed characters in the profile name:** `A-Za-z0-9-+_.`
* **Advantages of additional profiles:**
    * Testing new configurations
    * Experimenting with settings

## Creating Add-ons

### Add-on Structure

Each Open Server Panel add-on has the following minimum file structure:

```
.
├── data
│   └── <addon_name>                 # Add-on data directory (optional)
└── addons
    └── <addon_name>                 # Main add-on directory
        └── ospanel_data             # Service files (settings and configuration)
            ├── templates            # Templates directory
            ├── addon.dat            # Add-on description file
            ├── menu.ini             # Add-on menu settings file (additional menu items)
            └── lang                 # Language files directory (English.ini, Russian.ini, etc.)
```

### Creating an Add-on

1. **Create the directory structure:** Create directories as shown in the example above.
2. **Copy the add-on files:** Place the contents of your add-on in the `.\addons\<addon_name>` directory. For example, if you're installing the MongoDB Tools add-on, extract its distribution (ZIP archive) into this directory.
3. **Language files (optional):**
   * **Location:** `.\addons\<addon_name>\ospanel_data\lang`
   * **Content:** Add-on constants in the `[main]` section.
   * **Unique prefix:** Use a unique prefix in constant names (e.g., `myaddon_...`).
4. **Additional menu (optional):**
   * **Location:** `.\addons\<addon_name>\ospanel_data\menu.ini`
   * **Unique IDs:** Use unique IDs for sections. It's recommended to use a prefix equal to the add-on name.
5. **Configuration file templates:**
   * **Location:** `.\addons\<addon_name>\ospanel_data\templates`
6. **Description file:**
   * **Location:** `.\addons\<addon_name>\ospanel_data\addon.dat`
   * **Format:** INI file
   * **`[main]` section with parameters:**

      | Parameter | Description |
      |---|---|
      | `architecture` | Add-on architecture: `x64` or `x86` |
      | `category` | Add-on category (you can use existing categories or create a new one) |
      | `enabled` | Enable or disable the add-on: `yes` or `no` |
      | `license` | Link to the add-on license |
      | `license_type` | Add-on license type |
      | `min_windows_ver` | Minimum supported Windows version (see table below) |
      | `timestamp` | Add-on release timestamp |
      | `version` | Add-on version |

   * **Minimum Windows version:**

      | Version number | Windows version |
      |---|---|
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

7. **Restart Open Server Panel.**

To learn more about how add-ons work, you can study the structure and configuration files of any of the installed add-ons.

## Creating modules

### Module structure

Each Open Server Panel module has the following minimum file structure:

```
.
├── data
│   └── <module_name>                  # Module data directory (optional)
└── modules
    └── <module_name>                  # Main module directory
        └── ospanel_data              # Service files (source settings and configurations)
            ├── default               # Original profile directory
            │   ├── settings.ini      # Module settings file
            │   └── templates         # Templates directory
            ├── default_data          # Original profile data directory (optional)
            ├── module.dat            # Module description file
            ├── menu.ini              # Module menu configuration file (additional items)
            └── lang                  # Language files directory (English.ini, Russian.ini, etc.)
```

### Creating a module

1.  **Create a directory structure:** Create directories as shown in the example above.
2.  **Language files (optional):**
    * **Location:** `.\modules\<module_name>\ospanel_data\lang`
    * **Content:** Module constants in the `[main]` section.
    * **Unique prefix:** Use a unique prefix in the constant names (for example, `mymod_...`).
3.  **Additional menu (optional):**
    * **Location:** `.\modules\<module_name>\ospanel_data\menu.ini`
    * **Unique IDs:** Use unique IDs for sections that do not match the IDs from the `.\config\menu.ini` file. It is recommended to use a prefix equal to the module name.
4.  **Settings file:**
    * **Location:** `.\modules\<module_name>\ospanel_data\default\settings.ini`
5.  **Configuration file templates:**
    * **Location:** `.\modules\<module_name>\ospanel_data\default\templates`
6.  **Source data (optional):**
    * **Location:** `.\modules\<module_name>\ospanel_data\default_data` (for example, databases)
7.  **Description file:**
    * **Location:** `.\modules\<module_name>\ospanel_data\module.dat`
    * **Format:** INI file
    * **Section `[main]` with parameters:**

        | Parameter | Description |
        |---|---|
        | `architecture` | Module architecture: `x64` or `x86` |
        | `category` | Module category (you can use existing categories or create a new one) |
        | `exclusive` | Exclusive launch (only one module in this category can be enabled at a time): `yes` or `no` |
        | `fast_start` | Fast module start (without waiting for console initialization): `yes` or `no` |
        | `fast_stop` | Fast module stop (forced process termination): `yes` or `no` |
        | `ipv6_support` | IPv6 support: `yes` or `no` |
        | `ip_separator` | IP address separator in the module configuration (if multiple IP addresses are supported) |
        | `kill_names` | List of processes to terminate forcibly if the module cannot stop them on its own (for example, `epmd.exe test.exe`) |
        | `license` | Link to the module license |
        | `license_type` | Type of module license |
        | `min_windows_ver` | Minimum supported Windows version (see the table below) |
        | `timestamp` | Module release timestamp |
        | `version` | Module version |

    * **Minimum Windows version:**

        | Version number | Windows version |
        |---|---|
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
8.  **Copying settings and data:**
    *  **Settings:** Create a directory `.\config\<module_name>\default` and copy the contents of the directory `.\modules\<module_name>\ospanel_data\default` into it.
    * **Data:** Create a directory `.\data\<module_name>\default` and copy the contents of the directory `.\modules\<module_name>\ospanel_data\default_data` into it (if any).
9.  **Restart Open Server Panel.**

> [!CAUTION]
> Do not use the directories `.\modules\<module_name>\ospanel_data\default` and `.\modules\<module_name>\ospanel_data\default_data` to work with the module. These directories store the original profile and are used to restore the module settings.

## FAQ

### How to Enable the Imagick Extension?

To enable the Imagick extension, for example for PHP 8.1, follow these steps:

1. **Open the PHP 8.1 configuration file:**

   Navigate to the PHP 8.1 settings templates directory:

   ```
   .\config\PHP-8.1\default\templates\php.ini
   ```

2. **Edit `php.ini`:**

   Open the `php.ini` file in a text editor (such as Notepad++ or VS Code).

   Find the line containing `imagick` and make sure it's not commented out (no semicolon at the beginning of the line):

   ```ini
   extension = imagick
   ```

3. **Install the ImageMagick component (optional):**

   Install the ImageMagick component if it wasn't selected during the initial installation of Open Server Panel. To do this, run the Open Server Panel installer again, uncheck all components, and select only ImageMagick.

4. **Restart Open Server Panel:**

   After making changes, restart Open Server Panel. To do this:
   - Right-click on the Open Server Panel icon in the notification area
   - Select **Restart**

5. **Verify Imagick is working:**

   To make sure Imagick is enabled and working, create a file named `info.php` in the root directory of your web project with the following content:

   ```php
   <?php phpinfo(); ?>
   ```

   Open this file in a browser (for example, `http://example.local/info.php`) and find the Imagick section in the displayed information. If Imagick is enabled, you will see information about supported formats in the line next to **ImageMagick supported formats**.

After these steps, the Imagick extension should be successfully activated for PHP 8.1 in Open Server Panel.

### How to Enable the OCI8 Extension?

To enable the OCI8 extension, for example for PHP 8.1, follow these steps:

1. **Open the PHP 8.1 configuration file:**

   Navigate to the PHP 8.1 settings templates directory:

   ```
   .\config\PHP-8.1\default\templates\php.ini
   ```

2. **Edit `php.ini`:**

   Open the `php.ini` file in a text editor (such as Notepad++ or VS Code).

   Find the line containing `oci8` and make sure it's not commented out (no semicolon at the beginning of the line):

   ```ini
   ;extension = oci8
   ;extension = oci8_11g
   ;extension = oci8_12c
   extension  = oci8_19
   ```

   Activate only the extension version you need! It is forbidden to activate more than one OCI8 extension at the same time.

3. **Install the Instant Client component (optional):**

   Install the InstantClient component if it wasn't selected during the initial installation of Open Server Panel. To do this, run the Open Server Panel installer again, uncheck all components, and select only the required version of InstantClient.

   | Oracle Database version  | Recommended Instant Client ver. | Compatible Instant Client ver.|
   |--------------------------|---------------------------------|-------------------------------|
   | 11g Release 2 (11.2)     | 11.2                            | 11.2 -- 23.x (limited comp.)  |
   | 12c Release 1 (12.1)     | 12.1                            | 12.1 -- 23.x                  |
   | 12c Release 2 (12.2)     | 12.2                            | 12.2 -- 23.x                  |
   | 18c                      | 18.5                            | 18.x -- 23.x                  |
   | 19c                      | 19.x (LTS)                      | 19.x -- 23.x                  |
   | 21c (Innovation release) | 21.x                            | 21.x -- 23.x                  |
   | 23c (Current long-term)  | 23.3+ (e.g., 23.8)              | 23.x                          |

   Explanations:

   - Recommended version is the Instant Client version that matches the database version, especially if you're using specific functionality.
   - Compatible versions are Instant Client versions that can connect to the specified database version (Oracle maintains backward compatibility through the OCI protocol).
   - Oracle recommends using the same major version of Instant Client and Database unless there are compelling reasons to use a different one (for example, when upgrading the client without upgrading the server).

4. **Edit `settings.ini`:**

   Open the file `config\PHP-8.1\default\settings.ini` in a text editor (such as Notepad++ or VS Code).

   Find the line containing `used_addons_environment` and add the required version of Instant Client to the list of connected components:

   Before:
   ```ini
   used_addons_environment  = FFMpeg-7.1 Ghostscript-10.05 ImageMagick-7.1 Perl-5.32
   ```

   After:
   ```ini
   used_addons_environment  = FFMpeg-7.1 Ghostscript-10.05 ImageMagick-7.1 Perl-5.32 InstantClient-x.x
   ```

5. **Restart Open Server Panel:**

   After making changes, restart Open Server Panel. To do this:
   - Right-click on the Open Server Panel icon in the notification area
   - Select **Restart**

6. **Copy Oracle client configuration files:**

   Copy the configuration files `tnsnames.ora`, `sqlnet.ora`, `ldap.ora`, `oraaccess.xml`, obtained from your employer, to the directory `\addons\InstantClient-x.x\network\admin`.

7. **Verify OCI8 is working:**

   To make sure OCI8 is enabled and working, create a file named `info.php` in the root directory of your web project with the following content:

   ```php
   <?php phpinfo(); ?>
   ```

   Open this file in a browser (for example, `http://example.local/info.php`) and find the OCI8 section in the displayed information. If OCI8 is correctly enabled, you will see information about the Instant Client version in the line next to **Oracle Run-time Client Library Version**.

After these steps, the OCI8 extension should be successfully activated for PHP 8.1 in Open Server Panel.

### How to Enable the XDebug Extension?

To enable the XDebug extension, for example, for PHP 8.1, follow these steps:

1. **Open the PHP 8.1 Configuration File:**

    Navigate to the directory with the PHP 8.1 configuration templates:

    ```
    .\config\PHP-8.1\default\templates\php.ini
    ```

2. **Edit `php.ini`:**

    Open the `php.ini` file in a text editor (e.g., Notepad++ or VS Code).

    Find the line containing `xdebug` and ensure it is uncommented (without a semicolon at the beginning of the line):

    ```ini
    zend_extension = xdebug
    ```

3. **Configure XDebug Settings (Optional):**

    Here is an example of a basic configuration:

    ```ini
    [xdebug]
    xdebug.mode = debug
    xdebug.start_with_request = yes
    xdebug.client_host = "localhost"
    xdebug.client_port = 9003
    ```

    You can adjust the settings according to your needs.

4. **Restart Open Server Panel:**

    After making changes to `php.ini`, restart the PHP module to apply the new settings. To do this:

    - Right-click on the Open Server Panel icon in the system tray.
    - Select the required module and click **Restart**.

5. **Verify XDebug is Working:**

    To ensure XDebug is enabled and working, create a file named `info.php` in the root directory of your web project with the following content:

    ```php
    <?php phpinfo(); ?>
    ```

    Open this file in a browser (e.g., `http://example.local/info.php`) and look for the XDebug section in the displayed information. If XDebug is enabled and configured correctly, you will see information about XDebug.

After these steps, the XDebug extension should be successfully activated for PHP 8.1 in Open Server Panel.

### Why is phpMyAdmin not included in the distribution?

phpMyAdmin is not included in the Open Server Panel package. Each user can choose which tool to use for database management according to their preferences.

You can install any suitable tool, for example:

1. **Adminer**
    - **Supported Databases:** MySQL, MariaDB, PostgreSQL, SQLite, MS SQL, Oracle, Elasticsearch, MongoDB.
    - **Features:** Lightweight and fast web interface, multi-database support, extensibility through plugins.
    - [Download from the official site](https://www.adminer.org/)

2. **Another Redis Desktop Manager**
    - **Supported databases:** Redis.
    - **Features:** Fast and stable desktop client for Redis, cross-platform (Linux, Windows, Mac).
    - [Download from the official website](https://github.com/qishibo/AnotherRedisDesktopManager/)

3. **Antares SQL**
    - **Supported databases:** MySQL, PostgreSQL, SQLite, and others.
    - **Features:** Modern interface, tab support, SQL autocomplete, integration with other tools.
    - [Download from the official site](https://github.com/antares-sql/antares)

4. **DB Browser for SQLite**
    - **Supported Databases:** SQLite.
    - **Features:** Lightweight interface for working with SQLite databases, creating and editing tables, executing SQL queries.
    - [Download from the official site](https://sqlitebrowser.org/)

5. **DbGate**
    - **Supported databases:** MySQL, PostgreSQL, SQL Server, MongoDB, and others.
    - **Features:** Web-oriented interface, tab support, SQL editor, MongoDB support.
    - [Download from the official site](https://dbgate.org/)

6. **DbVisualizer**
    - **Supported Databases:** MySQL, PostgreSQL, Oracle, SQL Server, SQLite, and others via JDBC.
    - **Features:** Cross-platform, user-friendly graphical interface, support for multiple databases via JDBC, data analysis tools.
    - [Download from the official site](https://www.dbvis.com/)

7. **DBeaver**
    - **Supported Databases:** MySQL, MariaDB, PostgreSQL, SQLite, Oracle, SQL Server, DB2, Apache Family (Cassandra, Hive, etc.), MongoDB, Redis, and more.
    - **Features:** Cross-platform, ER diagrams support, data and SQL editor, data export/import.
    - [Download from the official site](https://dbeaver.io/)

8. **HeidiSQL**
    - **Supported Databases:** MariaDB, MySQL, MSSQL, PostgreSQL, SQLite, Interbase/Firebird.
    - **Features:** Lightweight and fast interface, SSH tunnel support, data export/import.
    - [Download from the official site](https://www.heidisql.com/)

9. **MySQL Workbench**
    - **Supported Databases:** MySQL, MariaDB.
    - **Features:** Database schema design tools (ER diagrams), SQL query editor, visual data modeling, MySQL server administration, user management, data export/import.
    - [Download from the official site](https://dev.mysql.com/downloads/workbench/)

10. **NoSQLBooster for MongoDB (free version)**
    - **Supported Databases:** MongoDB.
    - **Features:** Query editor and execution for MongoDB, auto-completion, data visualization, JavaScript support.
    - [Download from the official site](https://nosqlbooster.com/)

11. **pgAdmin**
    - **Supported Databases:** PostgreSQL.
    - **Features:** Comprehensive PostgreSQL management, SQL editing support, user and privilege management, data visualization.
    - [Download from the official site](https://www.pgadmin.org/)

12. **phpMyAdmin**
    - **Supported Databases:** MySQL, MariaDB.
    - **Features:** Web interface, convenient database management through a browser, multi-language support.
    - [Download from the official site](https://www.phpmyadmin.net/)

13. **SQL Workbench/J**
    - **Supported Databases:** MySQL, PostgreSQL, SQL Server, Oracle, and others via JDBC.
    - **Features:** Cross-platform, support for SQL scripts, data export/import, query editor.
    - [Download from the official site](http://www.sql-workbench.eu/)

14. **SQuirreL SQL**
    - **Supported Databases:** MySQL, PostgreSQL, Oracle, SQL Server, DB2, SQLite, and others via JDBC.
    - **Features:** Cross-platform, graphical interface, support for multiple databases via JDBC, extensibility through plugins.
    - [Download from the official site](http://squirrel-sql.sourceforge.net/)

15. **SQLyog Community Edition**
    - **Supported Databases:** MySQL, MariaDB.
    - **Features:** Intuitive graphical interface, tools for managing database data and structure, data export/import.
    - [Download from the official site](https://github.com/webyog/sqlyog-community/wiki/Downloads)

These programs offer a wide range of capabilities for database management and are suitable for various tasks—from simple data editing to complex analysis and visualization. We recommend choosing a tool that best meets your requirements and preferences. Installation and setup instructions can be found on the official websites of these tools.

### Why does Apache use so much memory?

The amount of memory used by Apache is directly dependent on two parameters: `ThreadStackSize` and `ThreadsPerChild`.

#### ThreadStackSize

`ThreadStackSize` is a configuration directive in the Apache web server that defines the stack size allocated for each thread in a multithreaded mode.

#### ThreadsPerChild

`ThreadsPerChild` is a configuration directive in the Apache web server that manages the number of threads each child process can create and handle simultaneously.

#### Default Values in Open Server Panel

In Open Server Panel, the default values are:
- `ThreadStackSize` — 8 MB
- `ThreadsPerChild` — 64

Thus, the minimum amount of memory used by Apache is 8 MB * 64 = 512 MB, not including the memory used by enabled PHP extensions. The more extensions are activated, the greater the memory usage per Apache thread.

#### Configuration Recommendations

1. **ThreadStackSize**: We do not recommend significantly reducing the `ThreadStackSize` value, as this may cause issues with PHP performance. Setting the value of this parameter above 8 MB generally does not have practical significance.
2. **ThreadsPerChild**: This parameter can be adjusted according to your needs, but we do not recommend setting the number of threads below 32. An excessively large value for this parameter may lead to the exhaustion of your computer's memory and associated issues.

Properly configuring these parameters will help optimize the memory usage of the Apache server, ensuring stable and efficient operation of your applications.

### How to edit the configuration template of a module

Let's consider an example of editing the `httpd.conf` template for the PHP 8.1 module:

#### Step 1: Locate the configuration template file

1. Navigate to the Open Server Panel installation directory (e.g., `C:\OSPanel`).
2. Go to `config\PHP-8.1\default\templates`.
3. Find the file `httpd.conf`.

#### Step 2: Edit the configuration file

1. Open `httpd.conf` in a text editor (e.g., Notepad++).
2. Make the necessary changes.
3. Save the file.

#### Step 3: Restart the module

1. Restart the module using the program menu or the console command `osp restart PHP-8.1`.
2. Ensure the module starts without errors.

Now you have successfully edited the Apache configuration in Open Server Panel 6.

### How to Configure VS Code Terminal

**Requirement:** Open Server Panel must be installed as a stationary (non-portable) installation.

If Open Server Panel is installed as portable, you must add the path to the `\bin` subdirectory of the Open Server installation directory to the **PATH** environment variable (see the [instructions](#how-to-configure-path-for-portable-installation)).

#### Method 1: Using the Graphical Settings Interface

1. **Open VS Code**.
2. Press `Ctrl + ,` (or go to menu: **File → Preferences → Settings**).
3. In the top right corner of the settings window, find the icon with a page and pencil (Open Settings (JSON)).
4. Click on it — the `settings.json` file will open (it will be created if it doesn't exist).
5. Insert the following content (see Important note below):
   ```json
   {
       "terminal.integrated.defaultProfile.windows": "OSPanel",
       "terminal.integrated.profiles.windows": {
         "OSPanel": {
           "path": "C:\\Windows\\System32\\cmd.exe",
           "args": ["/k", "osp project auto"]
         }
       }
   }
   ```
6. Save the file and restart VS Code.

#### Method 2: By Manually Creating the File

1. Open File Explorer and navigate to:  
   `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Code\User\`
2. If there's no `settings.json` file there, create it (right-click → Create → Text Document → rename to `settings.json`).
3. Open it with any text editor (or VS Code) and insert the following content (see Important note below):
   ```json
   {
       "terminal.integrated.defaultProfile.windows": "OSPanel",
       "terminal.integrated.profiles.windows": {
         "OSPanel": {
           "path": "C:\\Windows\\System32\\cmd.exe",
           "args": ["/k", "osp project auto"]
         }
       }
   }
   ```
4. Save the file and restart VS Code.

#### Important

- If the file already contains other settings, just **add** or **modify** only the necessary lines (`terminal.integrated.*`), don't delete everything else.
- If you work with third-party projects outside the Open Server Panel environment and don't want to see an error when launching the terminal when the project environment is not detected, replace the line:
`"args": ["/k", "osp project auto"]`
with
`"args": ["/k", "osp project auto 2>nul"]`.
- After making changes, be sure to **restart VS Code**.

Done! Now open your project folder and launch the terminal. To call the terminal, use ``Ctrl + ` `` or select the menu item **Terminal → New Terminal**.

### How to Configure PhpStorm Terminal

**Requirement:** Open Server Panel must be installed as a stationary (non-portable) installation.

If Open Server Panel is installed as portable, you must add the path to the `\bin` subdirectory of the Open Server installation directory to the **PATH** environment variable (see the [instructions](#how-to-configure-path-for-portable-installation)).

1. Open **PhpStorm**.
2. Go to menu:  
   **File → Settings** (or `Ctrl + Alt + S`).
3. In the opened window, select from the left menu:  
   **Tools → Terminal**.
4. Find the **Shell path** field.
5. Enter the following string:
   ```
   cmd.exe /k "osp project auto"
   ```
6. Click **OK** or **Apply** to save the settings.

#### Important

- If you work with third-party projects outside the Open Server Panel environment and don't want to see an error when launching the terminal when the project environment is not detected, replace the line:
`cmd.exe /k "osp project auto"`
with
`cmd.exe /k "osp project auto 2>nul"`.
- If something doesn't work, try completely restarting PhpStorm.

Done! Now open your project folder and launch the terminal. To call the terminal, use `Alt + F12` or select the menu item **View → Tool Windows → Terminal**.

### How to Configure PATH for Portable Installation

1. Find the folder where Open Server Panel is installed (e.g., `C:\OSPanel`).
2. Navigate to the `bin` subdirectory within that folder (e.g., `C:\OSPanel\bin`).
3. Copy the path to the `bin` folder.
4. Open Windows environment variables settings:
   - Right-click on the **This PC** icon → **Properties**.
   - Select **Advanced system settings** → **Environment Variables**.
   - In the **System variables** section, find the **Path** variable and select **Edit**.
   - Add the copied path to `bin` in a new line, click **OK**.
5. Restart your computer for the changes to take effect.

**Why this is needed:** If Open Server Panel is installed in portable mode, the `osp` command (and other OSPanel utilities) are not accessible from terminals in various IDEs without adding the path to the `bin` directory to the **PATH** environment variable.