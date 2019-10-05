_See the [Form Request Validation](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#form-request-validation) section to understand how to use those rules when validating form request._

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

[accepted]() - [active_url]() - [after]() - [after_or_equal]() - [alpha]() - [alpha_dash]() - [alpha_num]() - [bail]() - [before]() - [before_or_equal]() - [between]() - [boolean]() - [confirmed]() - [date]() - [date_equals]() - [date_format]() - [different]() - [digits]() - [digits_between]() - [dimensions]() - [distinct]() - [email]() - [ends_with]() - [exists]() - [file]() - [filled]() - [greater_than]() - [greater_than_or_equal]() - [image]() - [in]() - [in_array]() - [integer]() - [ip]() - [ipv4]() - [ipv6]() - [json]() - [less_than]() - [less_than_or_equal]() - [max]() - [mimetypes]() - [mimes]() - [min]() - [not_in]() - [not_regex]() - [nullable]() - [numeric]() - [present]() - [regex]() - [required]() - [required_if]() - [required_unless]() -  [required_with]() - [required_with_all]() - [required_without]() - [required_without_all]() - [same]() - [size]() - [sometimes]() - [starts_with]() - [string]() - [timezone]() - [unique]() - [url]() - [uuid]()

 