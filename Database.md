The database is an elementary feature of the engine. The engine already provides basic interfaces to ensure easy communication between the server and the database.\
_The interfaces use MySQLi from PHP._

### Usage of databases
If you have already added a database to the application configuration you can use it within your module. If not then [add a database](https://github.com/friefa/Plade/wiki/Configuration).

If you have already added a database you can use it like this for example:\
`DatabaseHandler::$Databases["Name"]->Query("SELECT * FROM test");`

**Note:** _As is the case by default, the DatabaseHandler must also be correctly initialized beforehand:_\
```php
        // Initialize the engine
        ApplicationConfig::Init();
        Logger::Init(ApplicationConfig::$LogFile);
        DatabaseHandler::Init(ApplicationConfig::$Databases);
```