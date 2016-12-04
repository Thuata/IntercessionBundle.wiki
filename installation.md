# Installation

## Step 1: Download the Bundle

In your composer.json file add the following lines :

```json
{
    "require": {
        "thuata/intercessionbundle": "^1"
    }
}

```

or directly with composer on command line :

```bash
composer require thuata/intercessionbundle
```

This command requires you to have Composer installed globally, as explained
in the [installation chapter](https://getcomposer.org/doc/00-intro.md)
of the Composer documentation.

## Step 2: Enable the Bundle

Then, enable the bundle by adding it to the list of registered bundles
in the `app/AppKernel.php` file of your project:

```php
<?php
// app/AppKernel.php

// ...
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
            // ...

            new Thuata\IntercessionBundle\ThuataIntercessionBundle,
        );

        // ...
    }

    // ...
}
```
