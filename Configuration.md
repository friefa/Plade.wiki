## Set-Up
You can set all global settings in the application configuration.

### Basic setup
```json
{
    "EngineVersion":"0.0.3",
    "EntryModule":"login",
    "DebugMode":"false",
    "IpLogging":"true",
    "LogFile":"logs.txt",
    "Replacements":
    {
        "applicationName":"Plade",
        "applicationDeveloper":"Fabian Friedl",
        "githubLink":"https://github.com/friefa/BABOOK/"
    },    

    "Databases":
    {
        "Test":
        {
            "Database":"test",
            "Host":"127.0.0.1",
            "Port":"3306",
            "User":"root",
            "Password":""
        },

        "Test2":
        {
            "Database":"test2",
            "Host":"123.45.23.1",
            "Port":"3306",
            "User":"root",
            "Password":"123456"
        }

    }
}
```

## Access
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