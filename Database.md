The database is an elementary feature of the engine. The engine already provides basic interfaces to ensure easy communication between the server and the database.\
_The interfaces use MySQLi from PHP._

***

### Usage of databases
If you have already added a database to the application configuration you can use it within your module. If not then [add a database](https://github.com/friefa/Plade/wiki/Configuration).

If you have already added a database you can use it like this for example:\
`DatabaseHandler::$Databases["Name"]->Query("SELECT * FROM test");`

**Note:** _As is the case by default, the DatabaseHandler must also be correctly initialized beforehand:_
```php
// Initialize the engine
ApplicationConfig::Init();
Logger::Init(ApplicationConfig::$LogFile);
DatabaseHandler::Init(ApplicationConfig::$Databases);
```

***

### Repository
You the standard interface is the interface between each entity and the database.\
An entity must implement the following methods:
```php
public abstract function Add(object &$obj); // Adds an objekt to the database table and may update the id of the referenced object 
public abstract function Delete(object $obj); // Deletes an object in the database table
public abstract function Update(object $obj); // Updates an object in the database table
public abstract function Select(object &$obj); // Selects and loads an object from the database table by reference and updates the referenced object
public abstract function SelectWhere($obj) : array; // Select multiple object from the database table by a reference object
```

***

### Example implementation
_Here is an example of how to provide an interface for an object:_

**Person**
```php
class Person
{
    public int $Id;
    public string $Name;
}
```

**PersonRepository**
```php
include_once("lib/database/repository.php");

class PersonRepository extends Repository
{
    public abstract function Add(object &$obj)
    {
        $query = sprintf("INSERT INTO `person` (`Name`) VALUES ('%s');", $obj->Name);
        $obj->Id = $this->Database->QueryInsert($query); // QueryInsert will return the last affected id
    }

    public abstract function Delete(object $obj);

    public abstract function Update(object $obj);

    public abstract function Select(object &$obj);

    public abstract function SelectWhere(object $obj) : array;
}
```

**Usage**
```php
$person = new Person();
$person->Name = "Peter";

$repo = new PersonRepository(DatabaseHandler::$Databases['personDatabase']);
$repo->Add($person);

echo $person->Id; // Outputs the current id of the person for example
```