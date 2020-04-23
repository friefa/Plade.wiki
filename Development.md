Here you will find useful information to develop your website with the PHP engine.
Before you start programming modules, please read something about the [modules](https://github.com/friefa/BABOOK/wiki/Modules).

### Start
Once you have structured and created your module you are ready to program the module.
In your main entry class in the main document of the module, you must clearly define your entry class. This must be of the type 'Module'. Here is a small example for the definition of the class:
```php
class Login extends Module
{
}
```

This class is loaded and initialized at the beginning of the Web application. If a constructor is used, it must not request any parameters.

### Set-Up
Now you must implement and define all abstract methods of the given module. The only method that needs to be implemented is `function render(array $params) : string`.
You can easily define them as follows:
```php
class Login extends Module
{
    /**
     * This method displays the module on the website.
     */
    function render(array $params) : string
    {
        return file_get_contents("modules/login/templates/login.html");
    }
}
```
When the module is called, it returns to the engine the template of the page to be displayed. You can feel free in the class and the method and execute and edit all the needs.