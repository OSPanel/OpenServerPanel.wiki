## Introduction

Open Server Panel is a powerful alternative to [WAMP](https://en.wikipedia.org/wiki/WAMP) stacks like Xampp, Wampserver, Laravel Herd, EasyPHP, Vertrigo, and similar solutions. This application runs on the Windows operating system, supports Apache and Nginx as web servers, and provides the ability to run various versions of PHP, MySQL, PostgreSQL, MongoDB, and other popular modules. If you have experience with similar software, mastering Open Server Panel will be straightforward.

## System Requirements

For Open Server Panel to function properly, the following is required:

| Component | Requirements |
|---|---|
| Operating System | Windows 10, Windows Server 2016 or later |
| Hardware Resources | At least 4 GB of RAM and 15 GB of SSD. |
| Required Software | MSVC++ Redistributable Packages (included) |
| File System | NTFS (network drives are not supported) |

> [!CAUTION]
> **Not supported** Linux, macOS, Windows XP, Windows 7, Windows 8, 32‑bit systems, or processors without SSE4.2.

With limited RAM (less than 4 GB), it may be necessary to limit the number of modules running simultaneously. On low-performance computers, it is recommended to run no more than one module of each type at a time.

## Getting Started

### Installation Recommendations

* **Installation Location:** For optimal performance, it is recommended to install Open Server Panel on an SSD. Installation on an HDD is supported, but may result in significant latency and reduced module performance.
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
    * Select the required components for installation and wait until their extraction is complete.

3. **Running the System Preparation Tool:**
    * After the installation is complete, run the **System Preparation Tool**. This utility requires administrator rights to run.
    * **Exceptions:** Running the **System Preparation Tool** is not required if you are only installing missing modules, and the same version of Open Server Panel is already installed.

4. **VPN/Proxy Configuration:**
   * **Exceptions:** Add the subnet `127.0.0.0/8` to the exception list of your VPN/proxy service.
   * **WARP 1.1.1.1:** If you are using Cloudflare WARP, you must also add this subnet to the exception list, as WARP routes all requests through its proxy. Without proper exception settings, utility tools will not be able to interact correctly with the Open Server Panel, resulting in connection errors.
   * **Browsers:** You also need to configure exception for local subnet in the proxy/VPN extension settings of your browsers. If you are using browser-based VPNs or proxies, make sure to add the same exception there.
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
        * `ospurl.exe failed to establish a connection with the program's API`: Configure the system firewall and/or proxy to allow the utilities included in the software suite to access the Open Server Panel API and the Internet.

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

### Example of Creating a Project

**1. Create the folder structure**
  - Create the project’s root directory, for example: `home\example.local`.
  - Inside it, create:
    - a `.osp` folder — for configuration files;
    - a `public` folder if needed — for your web project files.

**2. Restart Open Server Panel**
  - After restarting, the project will be detected automatically.
  - A basic set of configuration files, including `project.ini`, will appear in the `.osp` directory.
  - Select and change the engine versions (HTTP/NODE/PHP) via the program menu.

     If your project requires additional modules that are not included in the selected engines, specify them in the `environment` parameter of the `project.ini` file separated by spaces, then restart Open Server Panel again.

**3. Enable project modules**
  - In the program menu, select “Enable project modules” to activate the required modules.

**Important:**
- The project (domain) name cannot be `auto` — this is a reserved name.
- If multiple projects are placed in one root directory, you can add several configuration blocks to a single `project.ini` file.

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
geoipelookup                 Program for determining geolocation by IP address
geoipelookup6                Program for determining geolocation by IP address v6   
jq                          Lightweight and flexible command-line JSON processor
mmdbinspect                 Tool for searching records in one or more .mmdb databases
oha                         HTTP service load testing tool
sass                        Dart Sass — popular SASS/SCSS file compiler
sd                          Intuitive program for finding and replacing text in files
sqlite3                     Console client for working with SQLite databases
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

For the `osp off ...`, you can use the `all` argument instead of the module name.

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
* **Switching Between Projects:** To switch between projects in the console, use the `osp project ...` command, which activates the project environment (PHP/Apache/Node + modules and add-ons specified by the `environment` option in the `project.ini` file) and navigates to its root directory (see `project_root`).

### Enabling Multiple Modules

To run multiple modules simultaneously, use the `osp on` command for each module:

```
osp on Redis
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
osp add Redis
osp add MySQL-5.7
osp add PHP-7.4
```

#### With `PATH` Variable Isolation

To combine the environments of several modules with isolation from the system `PATH` variable, use the following commands:

```
osp use Redis
osp add MySQL-5.7
osp add PHP-7.4
```

#### Example Console Output

After executing the commands, you will see the following output in the console:

```
Redis: Module worker process started successfully
MySQL-5.7: Module worker process started successfully
PHP-7.4: Module worker process started successfully
Current environment: Redis
Current environment: Redis + MySQL-5.7
Current environment: Redis + MySQL-5.7 + PHP-7.4
```

#### Using the Combined Environment

Now you can work with PHP-7.4, MySQL-5.7, and Redis simultaneously:

```
php -v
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

| Variable               | Description |
|------------------------|-------------|
| `{app_start_command}`  | Project application start command (if configured) |
| `{backend_ip}`         | IP address for connecting to the backend |
| `{backend_port}`       | Port for connecting to the backend |
| `{base_dir}`           | Project root directory (where the `.osp` directory is located) |
| `{base_url}`           | Project URL |
| `{date_time}`          | Current date/time |
| `{host}`               | Domain name (Punycode is used for internationalized domains) |
| `{host_decoded}`       | Visible domain name (without Punycode) |
| `{host_scheme}`        | Project request scheme ("http" or "https", depends on the SSL setting in the project configuration) |
| `{http_engine}`        | Web server engine |
| `{http_port}`          | HTTP request port for the project |
| `{https_port}`         | HTTPS request port for the project |
| `{node_engine}`        | Node.js engine |
| `{php_engine}`         | PHP engine |
| `{project_root}`       | Project root directory |
| `{root_dir}`           | Open Server Panel root directory (full path) |
| `{root_drive}`         | Drive of the root directory |
| `{root_path}`          | Path to the Open Server Panel root directory |
| `{scheme_port}`        | Project request port (":{http_port}" or ":{https_port}", depends on the SSL setting in the project configuration). If {http_port} or {https_port} has the standard value 80 or 443, then {scheme_port} will be empty. |
| `{terminal_codepage}`  | Console encoding (see `terminal_codepage`) |
| `{web_root}`           | Public project directory |

In addition to template variables, you can use any [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%SYSTEMROOT%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

Please note that if you need to execute a command within the project environment, you need to activate the project environment using `osp project` before executing the command itself.

### Executing a Command in a Project Environment

The task name is required.

**Example of the `tasks.ini` file:**

```ini
[example.local]

Launch Node App         = * * * * * 1 * cmd.exe /c "osp project {host} start"
Backup                  = */5 * * * * * * cmd.exe /c "tar -czf {base_dir}\.osp\backup\{host_decoded}.tar.gz -C {web_root} *"
Laravel Schedule        = * * * * * * * cmd.exe /c "osp project {host} & php artisan schedule:run"

[forum.example.local]

Call cron.php via HTTPS = */30 * * * * * 0 wget.exe --secure-protocol=TLSv1_2 -q --no-cache https://{host}/cron.php -O nul
Call cron.php from PHP  = 0-59/2 * * * * * * cmd.exe /c "osp project {host} & php -f cron.php"
Backup                  = */5 * * * * 1 * cmd.exe /c "tar -czf {base_dir}\.osp\backup\{host_decoded}.tar.gz -C {web_root} *"
```

**Example of a task with saving output to a file:**

```ini
[my-project.loc]

Test Task               = * * * * * * * cmd.exe /c "osp project {host} & php -f {base_dir}\script.php >> {base_dir}\log.txt"
```

In this example, the task runs every minute and executes the `script.php` script using the PHP module selected for the project. The script's output will be written to the `log.txt` file.

## Working with Modules

### Basic Principles

* **Modules are disabled by default:** Before you start, enable the modules you need.
* **Parallel operation:** Modules can be launched in parallel without conflicts.
* **Isolated environment:** Each module runs in its own isolated environment, which prevents conflicts with other software.
* **Support for modules of the same type:** You can run multiple versions of the same module simultaneously (for example, MySQL 5.7 and MySQL 8.0).
* **Local IP addresses:** By default, all modules are configured to use only local IP addresses (except for the DNS and Mail category modules).
* **Standard ports and credentials:** Standard ports and logins are used. There are no default passwords or restrictions. These settings can be changed.

**Important:**

* **PostgreSQL and UAC:** Launching PostgreSQL modules is not possible when User Account Control (UAC) is disabled or when Open Server Panel is run with administrator rights.
* **Security:** Running Open Server Panel on public IP addresses without additional protection is **extremely dangerous**. This can lead to unauthorized access to your computer, up to and including complete control over the system and data loss.

**Security recommendations:**

* **Strong passwords:** Set strong passwords for all users whenever possible.
* **Access restriction:** Configure firewall rules, allowing access to modules only from trusted IP addresses.

### Additional Features

* **Support for `.user.ini`:** PHP modules support `.user.ini` files at the directory level. PHP looks for `.user.ini` in each directory, starting with the directory of the requested PHP file, and continues searching up to the root directory of the project. Only INI settings with `INI_PERDIR`, `INI_USER` and `INI_ALL` modes are recognized in `.user.ini` files.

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

Module | Host | Port | User | Password
-- | -- | -- | -- | --
Bind | localhost or any available IP | 53 | - | -
Blackfire | localhost | 8307 | - | -
MySQL-5.7 | MySQL-5.7, mysql-5.7, mysql-5.7.local | 3306 | root | -
Memcached | Memcached | 11211 | - | -
MongoDB-4.4 | MongoDB-4.4 | 27017 | - | -
PocketBase | PocketBase | 8090 | (set in PocketBase control panel) | (set in PocketBase control panel)
PostgreSQL-12 | PostgreSQL-12 | 5432 | postgres | -
RabbitMQ-3.13 | RabbitMQ-3.13 | 5672 | - | -
Redis | Redis | 6379 | - | -
SFTPGo | SFTPGo | sftp:22<br>ftp:21 | (set in SFTPGo control panel) | (set in SFTPGo control panel)
SMTP | localhost | 25 | - | -
Unbound | localhost or any available IP | 53 | - | -
Vault | Vault | 8200 | (set in Vault control panel) | (set in Vault control panel)

**API Addresses:**

* PocketBase API: `http://PocketBase:8090/api/`
* Vault API: `https://Vault:8200`

**SMTP Server:**

* To start the SMTP server, enable the Mailpit or Smtp4dev module.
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

**PHPINFO:** [PHP 7.2](https://ospanel.io/phpinfo/php-7.2.html) | [PHP 7.3](https://ospanel.io/phpinfo/php-7.3.html) | [PHP 7.4](https://ospanel.io/phpinfo/php-7.4.html) | [PHP 8.0](https://ospanel.io/phpinfo/php-8.0.html) | [PHP 8.1](https://ospanel.io/phpinfo/php-8.1.html) | [PHP 8.2](https://ospanel.io/phpinfo/php-8.2.html) | [PHP 8.3](https://ospanel.io/phpinfo/php-8.3.html) | [PHP 8.4](https://ospanel.io/phpinfo/php-8.4.html) | [PHP 8.5](https://ospanel.io/phpinfo/php-8.5.html)

> [!NOTE]
> If an extension is not available for a specific PHP version, it means that the extension’s developers do not provide it for that version of PHP.

### Extension Compatibility

> [!CAUTION]
> Do not change the order of extensions in the `php.ini` file template. Extensions are connected in a certain order, depending on each other, and may not work if the activation order is changed.

Don't enable all PHP extensions at once - only activate those that your websites actually need. This provides two advantages:

1. Less chance of extensions conflicting with each other
2. The program will run faster and use less computer memory

For example, if your site doesn't work with Redis NoSQL databases, you don't need to enable the redis extension.

Extension | Dependency | Incompatibility
-- | -- | --
blackfire | **Caution!** The extension may cause memory leaks. | ddtrace, ioncube, opcache, pcov, xdebug, xhprof
brotli | apcu |  
couchbase | apcu, igbinary, lz4, lzf |  
crypto | openssl |  
ddtrace |   | blackfire, ioncube, opencensus, pcov, xhprof
ev | openssl, sockets |  
event | openssl, sockets |  
exif | mbstring |  
igbinary | apcu |  
ioncube | **Caution!** The extension may cause PHP crashes. | ddtrace, blackfire, pcov, xhprof, xdebug
libevent | sockets |  
lz4 | apcu |  
mailparse | mbstring |  
memcached | apcu, igbinary, msgpack, lz4, lzf, zstd |  
mongodb | apcu, openssl, zstd |  
msgpack | apcu |  
oauth | curl |  
opcache |   | blackfire When xdebug or pcov are enabled, JIT compilation is disabled.
pcov |   | blackfire, ioncube, xdebug, xhprof
phalcon | curl, fileinfo, gd2, gettext, imagick, mbstring, openssl, pdo, psr |  
rdkafka |   | simple_kafka_client
redis | apcu, igbinary |  
simple_kafka_client |   | rdkafka
solr | curl |  
ssh2 | openssl |  
stomp | openssl |  
xdebug |   | blackfire, ioncube, opencensus, pcov, xhprof
xhprof |   | ddtrace, blackfire, ioncube, opencensus, pcov, xdebug
yac | apcu, igbinary, msgpack | Enabling in multiple PHP modules simultaneously is **not allowed**!
yar | curl, igbinary, msgpack |  
zstd | apcu |  

## Apache Modules

| Module | Link |
|---|---|
| `mod_antiloris` | [https://www.monshouwer.eu/download/mod_antiloris/](https://www.monshouwer.eu/download/mod_antiloris/) |
| `mod_authn_ntlm` | [https://github.com/YvesR/mod_authn_ntlm](https://github.com/YvesR/mod_authn_ntlm) |
| `mod_fcgid` | [https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html](https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html) |
| `mod_jk` | [https://tomcat.apache.org/connectors-doc/reference/apache.html](https://tomcat.apache.org/connectors-doc/reference/apache.html) |
| `mod_limitipconn` | [https://dominia.org/djao/limitipconn2.html](https://dominia.org/djao/limitipconn2.html) |
| `mod_log_dbd` | [https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/](https://sourceforge.net/p/dbd-modules/wiki/mod_log_dbd/) |
| `mod_log_rotate` | [https://github.com/JBlond/mod_log_rotate](https://github.com/JBlond/mod_log_rotate) |
| `mod_maxminddb` | [https://github.com/maxmind/mod_maxminddb](https://github.com/maxmind/mod_maxminddb) |
| `mod_vhost_dbd` | [https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/](https://sourceforge.net/p/dbd-modules/wiki/mod_vhost_dbd/) |
| `mod_view` |  |
| `mod_watch` | [https://github.com/pld-linux/apache-mod_watch](https://github.com/pld-linux/apache-mod_watch) |
| `mod_xsendfile` | [https://tn123.org/mod_xsendfile/](https://tn123.org/mod_xsendfile/) |

## Nginx Modules

The following Nginx modules have been added to the Open Server Panel distribution, which are not available in the original Nginx distribution:

| Module | Description |
|--------|-------------|
| `http_addition_module` | 📝 Add content before and after a response |
| `http_auth_request_module` | 🔐 Authentication via external service |
| `http_dav_module` | 📂 WebDAV methods |
| `http_flv_module` | 🎬 FLV streaming |
| `http_geoip_module` | 🌍 GeoIP legacy support |
| `http_gunzip_module` | 📤 Decompression for clients |
| `http_gzip_static_module` | 🗜️ Pre-compressed files |
| `http_image_filter_module` | 🖼️ Image processing |
| `http_mp4_module` | 🎥 MP4 streaming |
| `http_random_index_module` | 🎲 Random index file |
| `http_realip_module` | 🌐 Get the real client IP |
| `http_secure_link_module` | 🔗 Secure links |
| `http_slice_module` | ⚡ Large file caching by slices |
| `nginx_brotli_module` | 🗜️ Brotli advanced compression |
| `nginx_fancyindex` | 🎨 Fancy directory listings |
| `nginx_http_geoip2_module` | 🗺️ Modern GeoIP (MaxMind) |
| `poll_module` | ⚡ Optimized event handling |
| `stream_geoip_module` | 🌐 GeoIP for TCP/UDP streams |
| `stream_realip_module` | 📡 Real IP for streams |

## Project configuration

### Configuration file

Project settings are stored in the `<project>\.osp\project.ini` file.

* **Multiple domains/subdomains:** If a project contains multiple domains or subdomains, add a separate section for each in the `project.ini` file.

**Important:**

* **Applying changes:** Restart Open Server Panel to apply changes. If necessary, clear your browser's DNS cache.
* **Switching PHP/Web Servers/Node.js versions:** Restarting Open Server Panel is not required when changing the version of PHP, the web server, or Node.js via the program menu. All necessary restarts and initializations are performed automatically.  
* **Chromium-based browsers and IPv6:** Browsers based on the Chromium engine (Chrome, Edge, Vivaldi, Yandex Browser, etc.) cannot access local domains with IPv6 addresses if Internet access via the IPv6 protocol is unavailable. To work with such domains, use the Firefox browser or disable IPv6 for web server modules and domains.
* **VPN and proxy:** Local domains may be unavailable when using VPN or proxy. Add all local domains to VPN/proxy exceptions.
* **Name conflicts:** Do not create domains with names that match the names of modules or add-ons. Your project (domain) cannot be named `auto`. This name is reserved for system commands.
* **`localhost`:** Do not use `localhost` as a domain name. If this is absolutely necessary, specify `127.0.0.1` as the domain's `bind_ip`.

### Section `[domain_name]`

This section contains the main project settings. All parameters are optional.

* **Internationalized domains:** Both regular and Punycode representations are allowed.
* **IP addresses as domain names:** Using an IP address as a domain name is prohibited. For direct access to the domain via IP, please refer to the instructions below.

| Parameter             | Description |
|-----------------------|-------------|
| `app_start_command`   | Project start command (for example, `nodemon app.js`). You can use template variables.<br>Encoding: Code page 65001 (UTF-8) is used by default. You can change the code page with `chcp <CODEPAGE>`.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `backend_enabled`     | Enable/disable proxying to the Backend (`on`/`off`). Allows automatically routing all incoming project traffic (HTTP and HTTPS) to the backend server. Useful for testing or development when the frontend and backend are separated.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `off` |
| `backend_ip`          | IP address used to connect to the backend server.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `backend_port`        | Port number for connecting to the Backend.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `3000` |
| `base_url`            | URL opened when selecting Open project in browser in the Open Server Panel menu. You can use template variables.<br>Admin panel: Use this parameter to specify the URL of the CMS admin panel.<br>Default: `https://{host_decoded}` |
| `bind_ip`             | Domain IP address.<br>Multiple IPs: You can specify multiple IP addresses (space-separated) and use IPv6. When updating the HOSTS file, the first specified IP will be assigned to the domain.<br>Important: Do not assign the same IP address to domains with different `http_engine` values.<br>Automatic assignment: Leave the value empty to assign an IP automatically.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `environment`         | A space-separated list of add-ons and modules whose environments are attached to the project environment when activated with `osp project <DOMAIN>`.<br>System: Allows using programs installed on the system (e.g., `git.exe` or `ssh.exe`).<br>PHP/Web server/Node.js modules: The environments of these modules are always attached (if set for the domain) and do not need to be listed here.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `http2_enabled`       | Enable/disable HTTP/2 (`on`/`off`).<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `off` |
| `http_engine`         | The engine used as the web server for this domain.<br>Nonexistent module: If the specified module is not installed, the domain will be ignored.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `http_port`           | Port for HTTP protocol.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `80` |
| `https_port`          | Port for HTTPS protocol.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `443` |
| `node_engine`         | Node.js engine used to run this domain’s Node.js applications.<br>Node.js installation: Install the required Node.js version in advance using the NVM add-on.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `php_engine`          | PHP engine used to process this domain’s PHP files.<br>Nonexistent module: If the specified PHP module is not installed, the domain will be ignored.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `primary_domain`      | Used to specify the primary domain in projects with multiple domains/subdomains and is required for correct domain activation by the command osp project auto when it is determined by the current directory.<br>Default: `off` |
| `project_category`    | Project category in the program menu.<br>Hidden category: A special category `hidden` is available for service resources—projects in this category are not shown in the main menu. This is convenient for placing administrative tools such as phpMyAdmin. |
| `project_enabled`     | Enable/disable the project (`on`/`off`).<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `on` |
| `project_root`        | Project root directory used by the `osp project <DOMAIN>` command. You can use template variables.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Allowed characters: `A-Za-z0-9-+_.\:`<br>Default: `{base_dir}` |
| `server_aliases`      | Domain aliases (space-separated).<br>Other domains: You can use other domains as aliases (e.g., when moving a site to a new domain).<br>Important: Aliases like `*.example.local` are not supported by the Windows HOSTS file. Do not use `*` as a wildcard without activating a DNS module (Bind or Unbound) and properly configuring the domain zone.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `www.{host}` |
| `terminal_codepage`   | Console code page when working with the project environment (e.g., `65001` or `1251`). If the parameter is not set locally and globally, the code page configured for the PHP module environment will be used.<br>Inheritance: If the parameter is not set locally, the global value from the main Open Server Panel settings is used.<br>Default: (empty) |
| `tls_cert_file`      | Certificate file. You can use template variables.<br>**Allowed characters:** `A-Za-z0-9-+_.\:`<br>**Special value:** `acme`. Enables automatic TLS certificate management in Apache and Caddy (preferred).<br>**Default value:** automatically generated local certificate |
| `tls_enabled`         | Enable/disable SSL (`on`/`off`). If SSL is disabled, the domain will not be available over HTTPS.<br>Inheritance: If the parameter is not set, the global value from the main Open Server Panel settings is used.<br>Default: `on` |
| `tls_key_file`        | Key file. You can use template variables.<br>Allowed characters: `A-Za-z0-9-+_.\:`<br>Default: automatically generated key |
| `web_root`            | Public directory of the project. You can use template variables.<br> |

#### Template variables

| Variable              | Description |
|-----------------------|-------------|
| `{app_start_command}` | Project application start command (if configured) |
| `{backend_ip}`        | IP address for connecting to the backend |
| `{backend_port}`      | Port for connecting to the backend |
| `{base_dir}`          | Project root directory (where the `.osp` directory is located) |
| `{base_url}`          | Project URL |
| `{date_time}`         | Current date/time (only for `app_start_command`) |
| `{host}`              | Domain name (Punycode is used for internationalized domains) |
| `{host_decoded}`      | Human-readable domain name (without Punycode) |
| `{host_scheme}`       | Request scheme for the project ("http" or "https", depends on the SSL setting in the project configuration) |
| `{http_engine}`       | Web server engine |
| `{http_port}`         | HTTP request port |
| `{https_port}`        | HTTPS request port |
| `{node_engine}`       | Node.js engine |
| `{php_engine}`        | PHP engine |
| `{project_root}`      | Project root directory |
| `{root_dir}`          | Open Server Panel root directory (full path) |
| `{root_drive}`        | Drive of the root directory |
| `{root_path}`         | Path to the Open Server Panel root directory |
| `{scheme_port}`       | Project request port (":{http_port}" or ":{https_port}", depends on the SSL setting in the project).<br><br>If {http_port} or {https_port} has the standard value 80 or 443, then {scheme_port} will be empty. |
| `{terminal_codepage}` | Console code page (see `terminal_codepage`) |
| `{web_root}`          | Public directory of the project |

### **Domain Configuration with IP Address Access**

#### **Configuration Without Using a Router**

To enable domain access by IP address, follow these steps:

1. **Specify the IP address in the `bind_ip` parameter** — this is the primary IP to which the domain will be linked.
2. **Add the IP address to the `server_aliases` list** — if you want your resource to be accessible directly by IP, add this IP as an alias.

**Configuration When Using a Router**

If your server is **inside a local network** behind a router:

- In the `bind_ip` parameter, specify **the local static IP address of your computer** (for example, `192.168.1.100`).
- In the `server_aliases` parameter, add the **external static IP address** that your router received from your Internet Service Provider (e.g., `203.0.113.25`).
- Make sure that **port forwarding** is configured on your router — at minimum HTTP (port 80) and HTTPS (port 443) — to the internal IP address of your machine. For more details on configuring port forwarding, refer to your router's manual.

> [!IMPORTANT]
> Using a dynamic external IP address (which may change) can result in service unavailability. It is recommended to use a static external IP or configure dynamic DNS (DDNS).

> [!TIP]
> To make the domains accessible by name, you need to manually add them to the HOSTS file on the remote computer(s), specifying the corresponding external IP address.

### **Setting Up Let's Encrypt Certificates**

Apache and Caddy support obtaining Let's Encrypt TLS certificates on the fly.

- **Caddy is recommended**: certificate issuance and renewal happen **completely automatically**, with no additional steps required.
- **Apache**: does **not pick up Let's Encrypt certificates automatically**, so it requires a **manual restart**:
  - once — after obtaining the certificate for the first time;
  - then — **every 3 months** to apply renewed certificates.

> [!IMPORTANT]
> For a Let's Encrypt certificate to be successfully issued for your project, **the domain and its domain aliases** must meet **all** of the requirements listed below!

Requirements for the domain name and its domain aliases:

- consist only of letters, numbers, hyphens, dots, and the wildcard character `*`;
- do not start or end with a dot;
- are **not** `localhost` (they must be actual registered domain names);
- are **not** an IP address;
- contain **only one** wildcard `*` and **only in the leftmost (first) label**;
- all aliases must be configured in DNS and point **to this same server**;
- the domain's DNS **must not contain a CAA record**, or if one exists, it must authorize issuance for Let's Encrypt, for example:  
  `example.com.   CAA 0 issue "letsencrypt.org"`  
  `example.com.   CAA 0 issuewild "letsencrypt.org"`

#### **How to Enable Let's Encrypt**

In the `<project>\.osp\project.ini` file, set:

```ini
tls_cert_file = acme
tls_enabled = on
```

### Manual configuration setup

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
| `port` | Port of the module.<br>**Info:** This parameter is ignored for Apache, Nginx, Bind and Unbound modules. |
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
| `web_ui_url` | Module web interface URL (if available) |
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
| `{date_time}` | Current date/time (only for `start_command`) |
| `{ip}` | Module IP address(es) |
| `{port}` | Module port |
| `{log_level}` | Logging level |
| `{query_log_level}` | Query logging level |
| `{terminal_codepage}` | Console codepage |
| `{time_zone}` | Time zone in `Etc/GMT` format |

In addition to template variables, you can use [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%SYSTEMROOT%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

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

In addition to template variables, you can use [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%SYSTEMROOT%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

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
| `{parent_module}` | Parent module (specified in the descriptor file) |
| `{web_api_url}` | API URL for the web interface |
| `{web_panel_url}` | Web interface URL |
| `{windows_environment}` | Windows environment (original, formed when Open Server Panel starts) |

In addition to template variables, you can use [Windows environment variables](https://en.wikipedia.org/wiki/Environment_variable#Windows), for example: `%SYSTEMROOT%`, `%SYSTEMDRIVE%`, `%USERNAME%`, `%PATH%`, etc.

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
            ├── addon.ini            # Add-on description file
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
   * **Location:** `.\addons\<addon_name>\ospanel_data\addon.ini`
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
            ├── module.ini            # Module description file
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
    * **Location:** `.\modules\<module_name>\ospanel_data\module.ini`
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

3. **Install the Oracle Instant Client component (optional):**

   Install the Oracle Instant Client component if it wasn't selected during the initial installation of Open Server Panel. To do this, run the Open Server Panel installer again, uncheck all components, and select only the Oracle Instant Client.

4. **Edit `settings.ini`:**

   Open the file `config\PHP-8.1\default\settings.ini` in a text editor (such as Notepad++ or VS Code).

   Find the line containing `used_addons_environment` and add the Instant Client to the list of connected components:

   Before:
   ```ini
   used_addons_environment  = FFMpeg Ghostscript ImageMagick-vs16
   ```

   After:
   ```ini
   used_addons_environment  = FFMpeg Ghostscript ImageMagick-vs16 InstantClient
   ```

5. **Restart Open Server Panel:**

   After making changes, restart Open Server Panel. To do this:
   - Right-click on the Open Server Panel icon in the notification area
   - Select **Restart**

6. **Copy Oracle client configuration files:**

   Copy the configuration files `tnsnames.ora`, `sqlnet.ora`, `ldap.ora`, `oraaccess.xml`, obtained from your employer, to the directory `\addons\InstantClient\network\admin`.

7. **ODBC Driver:** If necessary, install the ODBC driver using the file `addons\InstantClient\odbc_install.exe`.

8. **Verify OCI8 is working:**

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

### What should be used to manage the data?

Each user can choose which tool to use for database management according to their preferences.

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

9. **MongoDB Compass**
    - **Supported databases:** MongoDB.
    - **Features:** Official GUI from MongoDB; visual browsing of collections and documents, query builder, Aggregation Pipeline Builder, schema validation, indexes, performance profiling, SSH/SSL connections.
    - [Download from the official site](https://www.mongodb.com/products/tools/compass)

10. **MySQL Workbench**
    - **Supported Databases:** MySQL, MariaDB.
    - **Features:** Database schema design tools (ER diagrams), SQL query editor, visual data modeling, MySQL server administration, user management, data export/import.
    - [Download from the official site](https://dev.mysql.com/downloads/workbench/)

11. **NoSQLBooster for MongoDB (free version)**
    - **Supported Databases:** MongoDB.
    - **Features:** Query editor and execution for MongoDB, auto-completion, data visualization, JavaScript support.
    - [Download from the official site](https://nosqlbooster.com/)

12. **pgAdmin**
    - **Supported Databases:** PostgreSQL.
    - **Features:** Comprehensive PostgreSQL management, SQL editing support, user and privilege management, data visualization.
    - [Download from the official site](https://www.pgadmin.org/)

13. **phpMyAdmin**
    - **Supported Databases:** MySQL, MariaDB.
    - **Features:** Web interface, convenient database management through a browser, multi-language support.
    - [Download from the official site](https://www.phpmyadmin.net/)

14. **SQL Workbench/J**
    - **Supported Databases:** MySQL, PostgreSQL, SQL Server, Oracle, and others via JDBC.
    - **Features:** Cross-platform, support for SQL scripts, data export/import, query editor.
    - [Download from the official site](http://www.sql-workbench.eu/)

15. **SQuirreL SQL**
    - **Supported Databases:** MySQL, PostgreSQL, Oracle, SQL Server, DB2, SQLite, and others via JDBC.
    - **Features:** Cross-platform, graphical interface, support for multiple databases via JDBC, extensibility through plugins.
    - [Download from the official site](http://squirrel-sql.sourceforge.net/)

16. **SQLyog Community Edition**
    - **Supported Databases:** MySQL, MariaDB.
    - **Features:** Intuitive graphical interface, tools for managing database data and structure, data export/import.
    - [Download from the official site](https://github.com/webyog/sqlyog-community/wiki/Downloads)

These programs offer a wide range of capabilities for database management and are suitable for various tasks—from simple data editing to complex analysis and visualization. We recommend choosing a tool that best meets your requirements and preferences. Installation and setup instructions can be found on the official websites of these tools.

### How to edit the configuration template of a module

Let's consider an example of editing the `httpd.conf` template for the Apache module:

#### Step 1: Locate the configuration template file

1. Navigate to the Open Server Panel installation directory (e.g., `C:\OSPanel`).
2. Go to `config\Apache\default\templates`.
3. Find the file `httpd.conf`.

#### Step 2: Edit the configuration file

1. Open `httpd.conf` in a text editor (e.g., Notepad++).
2. Make the necessary changes.
3. Save the file.

#### Step 3: Restart the module

1. Restart the module using the program menu or the console command `osp restart apache`.
2. Ensure the module starts without errors.

Now you have successfully edited the Apache configuration in Open Server Panel 6.

### How to Configure VS Code Terminal

**Requirement:** Open Server Panel must be installed as a stationary (non-portable) installation.

If Open Server Panel is installed as portable, you must add the path to the `\bin` subdirectory of the Open Server installation directory to the **PATH** environment variable (see the [instructions](#how-to-configure-path-for-portable-installation)).

You can change the terminal settings in one of two ways:

#### **Method 1: Through the VS Code interface**

1. **Open VS Code**.
2. Go to settings:  
   Press `Ctrl + ,` or select **File → Preferences → Settings** from the menu.
3. In the upper right corner of the settings window, click on the file and pencil icon (**Open Settings (JSON)**) — this will open the `settings.json` file (it will be created if it doesn't exist).

#### **Method 2: Through Windows Explorer**

1. Open Explorer and navigate to the folder:  
   `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Code\User\`
2. If the `settings.json` file doesn't exist — create it (right-click → Create → Text Document → rename to `settings.json`).
3. Open this file in any editor (for example, in VS Code).

**Further steps for both methods:**

4. Insert the following code into the opened `settings.json` (see Important note):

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

5. Save the file and restart VS Code.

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

**Why this is needed:** If Open Server Panel is installed in portable mode, the `osp` command (and other OSPanel utilities) won't be accessible from the terminal in various IDEs unless you add the path to `bin` to the **PATH** environment variable.

### How do I set up project debugging in VS Code?

To debug a PHP project in Open Server Panel through VS Code, you need to configure the Xdebug extension.

#### Step 1: Install the PHP Debug extension in VS Code

1. Open VS Code.
2. Go to the extensions section by pressing `Ctrl + Shift + X`.
3. Search for and install the **PHP Debug** extension (author: Xdebug).

#### Step 2: Enable and configure Xdebug

Using PHP 8.4 as an example:

1. Open the PHP configuration file:
   ```
   config\PHP-8.4\default\templates\php.ini
   ```

2. Find the line with Xdebug and make sure it's not commented out (no semicolon at the beginning):
   ```ini
   zend_extension = xdebug
   ```

3. Find the [xdebug] section and configure the Xdebug parameters:
   ```ini
   xdebug.mode = debug
   xdebug.start_with_request = yes
   ```

4. Save the file and restart the PHP 8.4 module through the Open Server Panel menu or with the command `osp restart PHP-8.4`.

#### Step 3: Create a debug configuration

1. In your project's root folder (next to the `.osp` directory), create a `.vscode` folder if it doesn't exist.

2. Inside `.vscode`, create a `launch.json` file with the following content:

   ```json
   {
       "version": "0.2.0",
       "configurations": [
           {
               "name": "Listen for Xdebug",
               "type": "php",
               "request": "launch",
               "port": 9003
           }
       ]
   }
   ```

3. (optional) If you're using symbolic links or your project location differs from its public directory location, you should add path mappings `pathMappings` to `launch.json`:

   ```json
   {
       "version": "0.2.0",
       "configurations": [
           {
               "name": "Listen for Xdebug",
               "type": "php",
               "request": "launch",
               "port": 9003,
               "pathMappings": {
                   "C:/OSPanel/home/myproject.local": "${workspaceFolder}"
               }
           }
       ]
   }
   ```
   
   In the `pathMappings` parameter, replace `C:/OSPanel/home/myproject.local` with the full path to your project's root directory in Open Server Panel.

   **Examples:**
   - `D:/OSPanel/home/test-project`
   - `C:/OSPanel/home/site.local`

#### Step 4: Start debugging

1. Set breakpoints on the lines you need by clicking to the left of the line number in the editor.

2. Start the debugger:
   - Press `F5`, or
   - Go to the **Run and Debug** section (sidebar) and select the **Listen for Xdebug** configuration.

3. Open your project in a browser.

4. VS Code will automatically stop at the breakpoints you've set, letting you step through the code and inspect variables.

**Important:** The debugger will also stop on errors that occur, even if no breakpoints are set. This lets you quickly detect and fix issues in your code.

### How do I add the OSPanel root CA certificate to Android?

To prevent the Android browser from complaining about the certificate, you need to install the Open Server Panel root CA certificate.

1. Copy the CA certificate file `C:\OSPanel\data\ssl\root\cert.crt` to your phone—for example, send it to yourself in Telegram as a file (document).

2. Open **Settings** → **Security and privacy** → **More security settings** → **Install from storage** → **CA certificate**.

3. Select the certificate file you've already downloaded to your phone and confirm the installation.

4. Verify the certificate was installed successfully: **Settings** → **Security and privacy** → **More security settings** → **User certificates**—the certificate should appear in this section.

5. To test, close the browser completely and reopen it → visit the site.

> [!IMPORTANT]
> You'll need to repeat the certificate installation procedure each time you generate a new Open Server Panel CA certificate with the command `osp cacert init`.

> [!TIP]
> On different Android firmwares and versions, the path in the settings section may have a different name and may be in a different location. Open **Settings** and in the **search bar** type one of: `certificate`, `credential`, `CA`, `install certificate`.

### How do I add the OSPanel root CA certificate to iPhone?

To prevent Safari on iPhone from complaining about the certificate, you need to install the Open Server Panel root CA certificate and enable trust for it.

1. Copy the CA certificate file to your phone: `C:\OSPanel\data\ssl\root\cert.crt`  
   Send it to yourself in Telegram as a file (document), or via AirDrop / iCloud (Files).

2. Install the certificate (profile):

   - Open Telegram → open the `cert.crt` file
   - Tap **Share** → **Save to Files** (if the installer didn't open immediately)
   - Open **Files** → find `cert.crt` → tap on it
   - You'll see **"Profile Downloaded"**
   - Open **Settings**
   - Open **Profile Downloaded** (at the top)  
     If this option isn't there: **Settings** → **General** → **VPN & Device Management**
   - Tap **Install** → enter your passcode → confirm

3. Enable trust for the root CA (required):

   - **Settings** → **General** → **About**
   - Scroll all the way down → **Certificate Trust Settings**
   - In the **"Enable Full Trust for Root Certificates"** section
   - Find the installed certificate → enable the toggle → confirm

4. Verification:

   - Close Safari completely
   - Reopen it → visit the site

> [!IMPORTANT]
> You'll need to repeat the certificate installation procedure each time you generate a new Open Server Panel CA certificate with the command `osp cacert init`.