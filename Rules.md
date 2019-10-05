_See the [Form Request Validation](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#form-request-validation) section to understand how to request those rules when validating form request._

## Add Rules

With the _withRules_ method, you can easily apply laravel powerful set of validation rules to validate your form's incoming data. All nodes of type inputs can add rules. The method accepts an array of rules.

```php
$form->add('text')
    ->withRules(['required' => 'required', 'max' => 10])
    ->save()
```

## Remove Rules

You can remove rules on any input using the _removeRules_ method. It accepts an array of rules to be removed.

```php
$input->removeRules(['required', 'max'])
    ->save();
```

Alternatively, you can remove a rule by passing a _null_ value to the _withRules_ method.

```php
$input->withHtmlAttributes(['required' => null, 'max' => null])
    ->save();
```

## List of available validation rules
