# Extension packaging
_Documentation coming soon_

# Authors
_Documentation coming soon_

# Requirements
_Documentation coming soon_

# Components
The default extension skeleton outputs just a license file and composer.json. Obviously this doesn't do anything. This section allows you to choose from a variety of typical components an extension could need, such as the files to create an ACP module, migrations, events, and tasks such as cron, CLI and notifications. The files generated for these components are simple yet fully working examples based off the ACME Demo extension. They are intended to give you a consistent and phpBB code-ready starting point, so you can focus more on writing your code and less on file structure and organization.

* [PHP event listeners](#php-event-listeners)
* [Styles listeners](styles-listeners)
* [Administration control panel (ACP)](#administration-control-panel-acp)
* [Moderator control panel (MCP)](#moderator-control-panel-mcp)
* [User control panel (UCP)](#user-control-panel-ucp)
* [Database migration](#database-migration)
* [Service](#service)
* [Controller (front page)](#controller-front-page)
* [Extension base (ext.php)](#extension-base-extphp)
* [Console command](#console-command)
* [Cron task](#cron-task)
* [Notifications](#notifications)
* [Tests (PHPUnit)](#tests-phpunit)
* [Travis CI configuration](#travis-ci-configuration)
* [Build script (phing)](#build-script-phing)

## PHP event listeners
PHP event listeners work with core events to inject code into phpBB. Core events 
are like hooks, and they can be found throughout phpBB's codebase at key points. 
They give your extension access to phpBB's variables and allow you to modify 
them or to inject additional PHP code during phpBB's execution.

The extension skeleton will generate a sample event listener PHP file and necessary 
services YAML file:

    vendor
    ├── package
    │   ├── config                 # The config dir contains all service config files
    │   │   ├── services.yml       # A config YAML file
    │   │   └── ...
    │   ├── event                  # The event dir contains all PHP event listeners
    │   │   ├── main_listener.php  # A sample PHP event listener
    │   │   └── ...
    │   └── ...
    └── ...

## Styles listeners
Style listeners use template events to inject HTML, JS and CSS into phpBB’s style 
files. Style listeners must be located in a directory named `event` to be recognized
as a template event. All files outside the `event` dir are seen as standard style
files.

`all/` Directory contains style files that can be used by any/all styles.

`prosilver/` Directory contains style files specifically for prosilver (and any 
styles that inherit from prosilver).

`subsilver2/` Directory contains style files specifically for subsilver2 (and 
any styles that inherit from subsilver2).

The extension skeleton will generate a sample template event listener HTML file for
prosilver:

    vendor
    ├── package
    │   ├── styles                         # The styles dir
    │   │   ├── prosilver                  # Dir containing prosilver style files
    │   │   │   ├── template               # Dir containing HTML template files
    │   │   │   │   ├── event              # Dir containing template event files
    │   │   │   │   │   ├── overall_header_navigation_prepend.html  # A template event
    │   │   │   │   │   └── ...
    │   │   │   │   └── ...
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

## Administration control panel (ACP)
Add a functional ACP module for an extension to the ACP’s Extensions tab.

The extension skeleton will generate all the files needed for a functioning ACP module
including its migration, language, style and PHP files:

    vendor
    ├── package
    │   ├── acp                          # Dir containing ACP module PHP files
    │   │   ├── main_info.php            # Module information
    │   │   ├── main_module.php          # Module execution logic
    │   │   └── ...
    │   ├── adm                          # Dir containing ACP module HTML templates
    │   │   ├── style                    # ACP templates are loaded from the style dir
    │   │   │   ├── acp_demo_body.html   # Sample ACP HTML template file
    │   │   │   └── ...
    │   │   └── ...
    │   ├── language                     # Dir containing language files
    │   │   ├── en                       # English language files (required)
    │   │   │   ├── common.php           # A language file used by the extension
    │   │   │   ├── info_acp_demo.php    # An auto-loaded lang file for ACP modules
    │   │   │   └── ...
    │   │   └── ...
    │   ├── migrations                   # Dir containing migration files
    │   │   ├── install_acp_module.php   # A migration installing the ACP module
    │   │   └── ...
    │   └── ...
    └── ...

> Note the ACP is not yet part of phpBB's container-based dependency injection 
system, so it does not utilise a services YAML file.

## Moderator control panel (MCP)
Add a functional MCP module tab for an extension to the MCP.

The extension skeleton will generate all the files needed for a functioning MCP module
including its migration, language, style and PHP files:

    vendor
    ├── package
    │   ├── language                        # Dir containing language files
    │   │   ├── en                          # English language files (required)
    │   │   │   ├── info_mcp_demo.php       # An auto-loaded lang file for MCP modules
    │   │   │   └── ...
    │   │   └── ...
    │   ├── mcp                             # Dir containing MCP module PHP files
    │   │   ├── main_info.php               # Module information
    │   │   ├── main_module.php             # Module execution logic
    │   │   └── ...
    │   ├── migrations                      # Dir containing migration files
    │   │   ├── install_mcp_module.php      # A migration installing the MCP module
    │   │   └── ...
    │   ├── styles                          # The styles dir
    │   │   ├── prosilver                   # Dir containing prosilver style files
    │   │   │   ├── template                # Dir containing HTML template files
    │   │   │   │   ├── mcp_demo_body.html  # Sample MCP HTML template file
    │   │   │   │   └── ...
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

> Note the MCP is not yet part of phpBB's container-based dependency injection 
system, so it does not utilise a services YAML file.

## User control panel (UCP)
Add a functional UCP module tab for an extension to the UCP.

The extension skeleton will generate all the files needed for a functioning UCP module
including its migration, language, style and PHP files:

    vendor
    ├── package
    │   ├── language                        # Dir containing language files
    │   │   ├── en                          # English language files (required)
    │   │   │   ├── info_ucp_demo.php       # An auto-loaded lang file for UCP modules
    │   │   │   └── ...
    │   │   └── ...
    │   ├── migrations                      # Dir containing migration files
    │   │   ├── install_ucp_module.php      # A migration installing the UCP module
    │   │   ├── install_user_schema.php     # Contains changes used in the new module
    │   │   └── ...
    │   ├── styles                          # The styles dir
    │   │   ├── prosilver                   # Dir containing prosilver style files
    │   │   │   ├── template                # Dir containing HTML template files
    │   │   │   │   ├── ucp_demo_body.html  # Sample UCP HTML template file
    │   │   │   │   └── ...
    │   │   │   └── ...
    │   │   └── ...
    │   ├── ucp                             # Dir containing UCP module PHP files
    │   │   ├── main_info.php               # Module information
    │   │   ├── main_module.php             # Module execution logic
    │   │   └── ...
    │   └── ...
    └── ...

> Note the UCP is not yet part of phpBB's container-based dependency injection 
system, so it does not utilise a services YAML file.

## Database migration
Migration files are used to make database changes. This includes adding data to tables
and schema changes which are changes to the database's tables and fields.

The extension skeleton will generate all of its sample migration files:

    vendor
    ├── package
    │   ├── migrations                      # Dir containing migration files
    │   │   ├── install_acp_module.php      # A migration installing the ACP module
    │   │   ├── install_mcp_module.php      # A migration installing the MCP module
    │   │   ├── install_ucp_module.php      # A migration installing the UCP module
    │   │   ├── install_user_schema.php     # Sample schema changes to the database
    │   │   └── ...
    │   └── ...
    └── ...

## Service
The Service component is a PHP class that does something behind the scenes. It 
is a class that can be accessed by controllers, event listeners, or control 
panel modules.

The extension skeleton will generate a sample class that simply returns the 
current user object. It shows how to use dependency injection for services and
parameters, thus it includes sample config and parameter YAML files:

    vendor
    ├── package
    │   ├── config              # The config dir contains all service config files
    │   │   ├── parameters.yml  # A parameter YAML file
    │   │   ├── services.yml    # A config YAML file
    │   │   └── ...
    │   ├── service.php         # A sample PHP file that contains a class/object
    │   └── ...
    └── ...

## Controller (front page)
Controllers are typically used for the front-facing files/classes. They run the 
code that produces a new and complete page that the user views. Examples of 
front-facing pages an extension may use include a news page, a blog, a FAQ, etc.

The extension skeleton generates a front-facing page that simply displays a message
to the user. Included with this component are the HTML template file for the page,
PHP and template event listeners (to demonstrate adding a link to the new page from
the nav bar), the language file, and the config and routing YAML files:

    vendor
    ├── package
    │   ├── config              # The config dir contains all service config files
    │   │   ├── routing.yml     # A routing YAML file
    │   │   ├── services.yml    # A config YAML file
    │   │   └── ...
    │   ├── controller             # Dir containing controller files
    │   │   ├── main.php           # A sample controller class
    │   │   └── ...
    │   ├── event                  # The event dir contains all PHP event listeners
    │   │   ├── main_listener.php  # A sample PHP event listener
    │   │   └── ...
    │   ├── language               # Dir containing language files
    │   │   ├── en                 # English language files (required)
    │   │   │   ├── common.php     # A language file used by the extension
    │   │   │   └── ...
    │   │   └── ...
    │   ├── styles                      # The styles dir
    │   │   ├── prosilver               # Dir containing prosilver style files
    │   │   │   ├── template            # Dir containing HTML template files
    │   │   │   │   ├── demo_body.html  # An HTML template used by the controller
    │   │   │   │   └── ...
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

## Extension base (ext.php)
The optional ext.php file can be used to run code before or during extension 
installation and removal operations. This is most useful if your extension needs to
run code when it is enabled, disabled, or purged. Extensions have also used it to 
check if phpBB satisfies the requirements of the extension before proceeding with 
installation, to define class constants, and more.

The extension skeleton will generate a sample ext.php class. This class is empty
by default but can be populated with methods when used with other components (such
as Notifications):

    vendor
    ├── package
    │   ├── ext.php  # A sub class. The class and file name can not be changed.
    │   └── ...
    └── ...

## Console command
Extensions can add their own commands to phpBB's command line interface (CLI). This
is useful for extension that can provide additional terminal commands to 
perform certain actions.

The extension skeleton will generate a simple CLI command, including the necessary
language and config files:

    vendor
    ├── package
    │   ├── config             # The config dir contains all service config files
    │   │   ├── services.yml   # A config YAML file
    │   │   └── ...
    │   ├── console            # Dir containing CLI related classes
    │   │   ├── command        # Dir containing CLI command classes
    │   │   │   ├── demo.php   # A sample CLI command class
    │   │   │   └── ...
    │   │   └── ...
    │   ├── language           # Dir containing language files
    │   │   ├── en             # English language files (required)
    │   │   │   ├── cli.php    # A language file used by the extension
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

## Cron task
A cron task allows an extension to schedule and run actions at specific time 
intervals.

The extension skeleton will generate a simple cron task, including the necessary
migration and config files:

    vendor
    ├── package
    │   ├── config             # The config dir contains all service config files
    │   │   ├── services.yml   # A config YAML file
    │   │   └── ...
    │   ├── cron               # Dir containing cron related classes
    │   │   ├── task           # Dir containing cron task classes
    │   │   │   ├── demo.php   # A sample cron task class
    │   │   │   └── ...
    │   │   └── ...
    │   ├── migrations            # Dir containing migration files
    │   │   ├── install_cron.php  # A migration installing cron related configs
    │   │   └── ...
    │   └── ...
    └── ...

## Notifications
Notifications allow an extension to notify users of specific activities through 
phpBB's notification system.

The extension skeleton will generate a sample notification, including the necessary 
language and config files. Additionally it will generate an ext.php file with 
important actions that must run during an extension's enable, disable and purge
steps:

    vendor
    ├── package
    │   ├── config             # The config dir contains all service config files
    │   │   ├── services.yml   # A config YAML file
    │   │   └── ...
    │   ├── ext.php                   # Contains enable, disable and purge steps
    │   ├── language                  # Dir containing language files
    │   │   ├── en                    # English language files (required)
    │   │   │   ├── common.php        # A language file used by the extension
    │   │   │   ├── info_ucp_demo.php # A UCP language file used by the notification
    │   │   │   └── ...
    │   │   └── ...
    │   ├── notification       # Dir containing notification related classes
    │   │   ├── type           # Dir containing notification types
    │   │   │   ├── demo.php   # A sample notification type class
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

## Tests (PHPUnit)
Unit tests can test an extension to verify that specific portions of its source 
code work properly. This helps ensure basic code integrity and prevents regressions 
as an extension is being developed and debugged.

The extension skeleton will generate some basic sample unit and functional tests:

    vendor
    ├── package
    │   ├── phpunit.xml.dist          # A PHPUnit configuration file
    │   ├── tests                     # Dir containing test scripts
    │   │   ├── controller            # Example dir containing controller tests
    │   │   │   ├── main_test.php     # A simple unit test (tests a controller class)
    │   │   │   └── ...
    │   │   ├── dbal                  # Example dir containing dbal tests
    │   │   │   ├── fixtures          # Dir containing database test fixtures
    │   │   │   │   ├── config.xml    # A database test fixture of the config table
    │   │   │   │   └── ...
    │   │   │   ├── simple_test.php   # A simple test (tests a database interaction)
    │   │   │   └── ...
    │   │   ├── functional            # Dir containing functional tests
    │   │   │   ├── demo_test.php     # A simple funtional test
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

## Travis CI configuration
Travis CI is a platform for running your PHPUnit tests on a GitHub repository. 

The extension skeleton will generate the basic config and script files needed to 
test your phpBB extension with each commit and pull request pushed to your GitHub
repository:

    vendor
    ├── package
    │   ├── .travis.yml           # A Travis CI configuration file
    │   ├── tests                 # Dir containing PHPUnit tests
    │   ├── travis                # Dir containing Travis CI scripts
    │   │   ├── prepare-phpbb.sh  # Script required by Travis CI during testing
    │   │   └── ...
    │   └── ...
    └── ...

> Warning: The `.travis.yml` is an invisible file. You can only edit it from a Text 
Editor or IDE that is capable of handling invisible files.

> Note: The extension skeleton currently does not allow you to generate the Travis CI
component without also generating the PHPUnit tests component. This is because without
tests, there no benefit to using Travis CI.

## Build script (phing)
A phing build script is generated for your extension which can be used to 
generate build packages to help simplify the release or deployment processes.

To run the build script, use the following console commands:

```bash
# Navigate to the root of your extension
cd ./path/to/phpBB/vendor/package

# If you don't already have phing installed, get from composer:
php ./path/to/composer.phar install

# Run phing:
php vendor/bin/phing
```

After phing successfully completes its process, a `build` folder will be added to
your repository:

    vendor
    ├── package
    │   ├── build.xml     # A phing build configuration file
    │   ├── build         # Dir used by the build process
    │   │   ├── checkout  # A zipped archive of your current git repository
    │   │   ├── package   # The packaged extension, as built by phing
    │   │   ├── upload    # The packaged extension, zipped for distribution
    │   │   └── ...
    │   └── ...
    └── ...

> Note: never commit the build directory to Git or your repository. You should add
`build/` to your `.gitignore` to ensure git ignores this directory.