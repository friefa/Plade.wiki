You can log errors from anywhere. If the DebugMode is enabled the logger will also log the errors on the page. Otherwise it writes this log file only which is predefined in the application configuration.

### Usage
You have access to the logger once it has been initialized.

That the logger is able to log the classname to see exactly where the error is occurred, the method `Log()` has the following syntax: `Logger::Log(string $logText, object $class);`

**Variant 1: Class-Transfer**\
If you want to write a log line within an object you can do this for example as follows:\
`Logger::Log("An error has occurred", $this);`\
You just have to pass the object from the context with `$this` and the logger will do the job.\
Example output: `[26.04.2020 01:59:35] (localhost) <Classname> An error has occurred`

**Variant 2: String-Transfer**\
If you want to log an error inside a static method or from outside, you cannot pass an object. Instead, just pass a string to the logger:\
`Logger::Log("An error has occurred", "Test");`\
Example output: `[26.04.2020 01:59:35] (localhost) <Test> An error has occurred`

### Data fields
The logger has the following retrievable data fields:
* `Logger::$Initialized` (Indicates whether the logger was correctly initialized)

### Example
The following is a practical example, as it is already used within the engine to log errors:

```php
    /**
     * This method initializes a modular dependency by its name and type.
     */
    public function Init(string $dependencyName, string $dependencyType) : void
    {   
        $this->FileName = $dependencyName;
        $this->Type = ModuleDependencyType::GetType($dependencyType);

        if (UrlUtils::IsValid($dependencyName))
        {
            $this->CDN = true;
        }
        else 
        {
            $this->CDN = false;
        }

        if ($this->Type == -1)
        {
            Logger::Log("Invalid dependency type '".$dependencyType."'", $this);
        }
    }
```
