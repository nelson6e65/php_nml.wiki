## Non Composer installation
**Is highly recommended to use [Composer](https://getcomposer.org) to install and update this PHP package by following the [install instructions in README file](https://github.com/nelson6e65/php_nml#installation).**

If you don't want to use Composer (or you are not able to), you can follow this instructions to install this package into your `vendor` directory as `nelson6e65/php_nml`.

### Before installing
This instructions assumes that your current directory is your *project root directory*. Use `cd` command as you need. Ejample:

```bash
cd /var/www/html/my-awesome-php-project
```

Also, if not already created, create your `vendor` directory:

```bash
mkdir vendor
```

**Note**: You may need to install [Git](http://git-scm.com) in order to run some commands in the next steps.

### Installing

#### Via git submodule

```bash
git submodule add https://github.com/nelson6e65/php_nml.git vendor/nelson6e65/php_nml
git submodule init
git submodule update
```

Finally, install dependencies manually (see below).

> Read more about Git submodules [here](http://git-scm.com/book/en/v2/Git-Tools-Submodules).

#### Manually
- Download the latest [release](https://github.com/nelson6e65/php_nml/releases).
- Unzip that download.
- Rename the resulting folder to `php_nml`.
- Then move this folder into your `vendor/nelson6e65` directory (create parent folders as needed).
- Install dependencies manually (see below).


### Install dependencies
Instructions are similar to this. You must follow the specific instructions for Cake Utility in https://github.com/cakephp/utility and install latest release (3.0.x).

> For consistence, you should use your `vendor/cakephp/utility` directory to install it.

After install, you must to load `Cake\Utility\Text` class, including `Text.php` directly or register an autoloader for that classes.

This is an autoloader example for `Cake\Utility` namespace (if installed in your `vendor` directory as `cakephp/utility`).

```php
<?php
// File: vendor/autoload_nml_dependencies.php
// Cake\Utility location: vendor/cakephp/utility

function autoload_nml_dependencies($class)
{
    static $DS = DIRECTORY_SEPARATOR;

    if ($class[0] == '\\') {
        $class = substr($class, 1);
    }

    $classArray = explode('\\', $class);

    if ($classArray[0] == 'Cake') {
        $classArray[0] = 'cakephp';
        if ($classArray[1] == 'Utility') {
            $classArray[1] = 'utility';
        } else {
            // Is not a 'Cake\Utility' namespace.
            return;
        }
    } else {
        // Is not a 'Cake' namespace.
        return;
    }

    $path = sprintf('%s'.$DS.'%s.php', __DIR__, implode($DS, $classArray));

    if (is_file($path)) {
        require_once($path);
    } else {
        // throw new InvalidArgumentException("Error loading '$class' class. File '$path' is not present.");

    }
}

spl_autoload_register('autoload_nml_dependencies');
?>
```
