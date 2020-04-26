## Basics
Modules are the core of the web application.
For example, if you want to display a new page or a small info box, you can develop them as modules and simply integrate them.

### Localization
In the web application, modules are always stored in the /modules folder. There they are automatically read and loaded by the engine.

### Structure
A module always has the same structural design. However, the template files and the dependencies can vary.

The folder always has the following structure:
```
/yourModule
    /dependencies
        /example.js
        /example.css
    
    /templates
        /example.html

    /config.json
    /yourModule.php
```

### Configuration
The configuration of a module is always defined in the `config.json'.
The name of the main folder of the module together with the naming convention defined in the configuration file determines the name of the module. With this name the module can be used, retrieved and called later.
The version of a module must match the engine used version. If a new version is released, the versions of the written modules can be adjusted, as long as no breaking changes have been made.
The aim is to identify older modules and to adapt them to the new version if necessary.

The configuration file looks like the following:
```json
{
    "ModuleName":"yourModule",
    "Developer":"Your Name Here",
    "Version":"0.0.3",
    "Entry":"yourModule.php",
    "EntryClass":"YourModule",
    "Dependencies":
    {
        "box":"module",
        "https://fonts.googleapis.com/icon?family=Material+Icons":"css",
        "https://code.getmdl.io/1.3.0/material.indigo-pink.min.css":"css",
        "https://code.getmdl.io/1.3.0/material.min.js":"js"
    }
}
```

* `ModuleName` defines the name of the module as well as the name of the main folder of the module.
* `Developer` defines the developer of the module.
* `Version` defines the supported engine version of the module.
* `Entry` defines the main file in which also the starting point of the module is selected.
* `EntryClass` defines the class name in the start file to be initiated.
    * Note that the `EntryClass' must be of type module (see /lib/module.php)
* `Dependencies` defines all required dependencies of the module, these do not necessarily have to be represented in the module itself, but must at least be inheritable from another module. The following dependency types can be used:
    * Note the following structure in the configuration: _`"Dependency":"Type"`_
    * `css` implements the dependency as a simple stylesheet.
    * `js` implements the dependency as a simple Javascript.
    * `jsmodule` implements a dependent JavaScript document as a module.
    * `jsdefer` implements a dependent simple JavaScript and initiates it only when the page is fully loaded.
    * `module` makes the module dependent on the defined module and can then be used by the module.
    * It is automatically detected whether the dependency is a local dependency or a CDN dependency.

### Global variables
You can use global variables in your module that are either set in the application configuration or provided by the engine itself.

# Application configuration
You can access the application configuration from anywhere in your module.

You can call up the following configurations:
* `ApplicationConfig::$Initialized` (Indicates whether the configuration was successfully initialized)
* `ApplicationConfig::$EngineVersion` (Specifies the current engine version as string)
* `ApplicationConfig::$EntryModule` (Determines the entry or standard module of the application)
* `ApplicationConfig::$DebugMode` (Specifies whether the DebugMode is activated)
* `ApplicationConfig::$IpLogging` (Indicates whether logging of the Ip's is activated)
* `ApplicationConfig::$LogFile` (Specifies where the log file should be saved)
* `ApplicationConfig::$Databases["DatabaseName"]` (Provides all set database connections by name)
* `ApplicationConfig::$Replacements["%ExampleReplacement%"]` (Provides all text replacements)