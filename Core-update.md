## Introduction

laravel-form-maker has been built from the ground up to be a modular api that you can easily modify to fit your unique needs. Most of the package core services and models are bind to the service container and can be swap with your own implementation with ease. 

## Overview

In _config/form-maker.php_ you will see a list of all the services and models that you can customize. All those classes implements a contract that your new service has to respect in order to be accepted. Most of the time, you just need to extends the existing class that you want to tweak and overwrite the methods or attributes listed on it. After you will need to update the path in the config file to your new implementation file. You will see some examples bellow.

## Examples

### Whitelist an html attribute on the Checkbox class

All models has a different whitelist of html attributes they support. If for any reason, you need to add one to the list, you can do has follow : 

1. Extends the existing checkbox class
```php 
use Belvedere\FormMaker\Models\Nodes\Inputs\Checkbox\Checkboxer;

class Checkbox extends Checkboxer
{
    //
}
```

2. Add your custom attribute in the list.
```php 
use Belvedere\FormMaker\Models\Nodes\Inputs\Checkbox\Checkboxer;

class Checkbox extends Checkboxer
{
    /**
     * Checkbox constructor.
     *
     * @param array $attributes
     */
    public function __construct(array $attributes = [])
    {
        parent::__construct($attributes);

        $this->addAvailableAttributes([
            'custom-attribute',
        ]);
    }
}
```

3. Update the checkbox path to your new implementation in the config file.
```php 
    'nodes' => [
        'inputs' => [
            'checkbox' => \App\Form\Checkbox::class,
            ...
        ],
    ],
```