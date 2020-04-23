Here you will find useful information to develop your website with the PHP engine.
Before you start programming modules, please read something about the [modules](https://github.com/friefa/BABOOK/wiki/Modules).

# Start
Once you have structured and created your module you are ready to program the module.
In your main entry class in the main document of the module, you must clearly define your entry class. This must be of the type 'Module'. Here is a small example for the definition of the class:
```php
class Login extends Module
{
}
```

This class is loaded and initialized at the beginning of the Web application. If a constructor is used, it must not request any parameters.

***

# Set-Up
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

***

# Hooks
If you have a larger module that you can swap out into smaller modules, you must be able to nest modules within each other. To do this, you only have to define in the module template where the submodule should be located. This can also be done generically and handled by the PHP script. Statically, for example, it looks like this:

```html
/*Html-File of the main module*/

{hook.example}
```

```html
/*Html-File of the example module*/

<p>Example got hooked!</p>
```

Of course you only have to specify that the module should be hooked. This is also done in the PHP script of the module:
```php
/**
 * This module represents the main module of the web application.
 */
class Login extends Module
{
    /**
     * This method displays the module on the website.
     */
    function render(array $params) : string
    {
        $template = file_get_contents("modules/login/templates/login.html");
        parent::InsertHooks($template, $this->ModuleConfig->Dependencies, $params);

        return $template;
    }
}
```
The engine already provides such interfaces and lets you nest modules within each other based on the dependencies. In this case, the method `protected function InsertHooks(string &$template, array $dependencies, array $params)` is doing the hooks of the module. In summary, you can say that only two statements are needed to nest and swap modules.

***

# Replacements
If you want to create parameterized global text replacements or simply want to include or replace globally set variables in an existing module template, you can do this for example as follows:

**HTML-Template**
```html
<title>%title%</title>
```

**Module-Script**
```php
/**
 * This object is a module that implements the header and all dependencies.
 */
class HeaderModule extends Module
{
    /**
     * This method displays the module on the page.
     */
    function render(array $params) : string
    {
        $template = file_get_contents("modules/headerModule/templates/header.html");
        parent::InsertReplacements($template, $params);

        return $template;
    }
}
```
The parent object 'Modules' already offers a method for this with which such replacements in the template are very easily possible using the parameters. (`parent::InsertReplacements($template, $params);`)

Note: Text replacements must always be specified in the template according to the scheme '%VAR%'. You can either set the parameters globally or pass them as parameters to the main entry point of the application. For example, you can pass them with `$_GET` or `$_POST`. These transfers must also have the format above.

***

# Portals
If you want to navigate from one module or from one page to another, you can easily do this with a so-called 'portal'. In principle, this works just like a hook of a module. A portal returns the href link to the specified module and can easily be applied to buttons or other html objects.

Example:
```html
<div class="mdl-card__actions mdl-card--border">
    <a class="mdl-button mdl-button--colored mdl-js-button mdl-js-ripple-effect" {portal.box}>
        Get Started
    </a>
</div>
```
**Note:** _The portal have to be in a valid html tagline._

```php
/**
 * This module represents the main module of the web application.
 */
class Login extends Module
{
    /**
     * This method displays the module on the website.
     */
    function render(array $params) : string
    {
        $template = file_get_contents("modules/login/templates/login.html");
        parent::InsertPortals($template, $this->ModuleConfig->Dependencies, $params);

        return $template;
    }
}
```

As you can see here, the mother object 'modules' already provides a method to integrate and realize all occurring 'portals'.

***

# Questions
If you have any questions, you can [create a ticket](https://github.com/friefa/BABOOK/issues/new/choose).