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

 
## accepted

> The field under validation must be yes, on, 1, or true. This is useful for validating "Terms of Service" acceptance.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-accepted)

```php
$form->add('text')
    ->withRules(['accepted' => 'accepted'])
    ->save();
```

## active_url

> The field under validation must have a valid A or AAAA record according to the dns_get_record PHP function.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-active-url)

```php
$form->add('url')
    ->withRules(['active_url' => 'active_url'])
    ->save();
```

## after:date

> The field under validation must be a value after a given date. The dates will be passed into the strtotime PHP function

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-after)

```php
$form->add('date')
    ->withRules(['after' => 'tomorrow'])
    ->save();
```

## after_or_equal:date

> The field under validation must be a value after or equal to the given date.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-after-or-equal)

```php
$form->add('date')
    ->withRules(['after_or_equal' => 'tomorrow'])
    ->save();
```

## alpha

> The field under validation must be entirely alphabetic characters.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-alpha)

```php
$form->add('text')
    ->withRules(['alpha' => 'alpha'])
    ->save();
```

## alpha_dash

> The field under validation may have alpha-numeric characters, as well as dashes and underscores.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-alpha-dash)

```php
$form->add('text')
    ->withRules(['alpha_dash' => 'alpha_dash'])
    ->save();
```

## alpha_num

> The field under validation must be entirely alpha-numeric characters.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-alpha-num)

```php
$form->add('text')
    ->withRules(['alpha_num' => 'alpha_num'])
    ->save();
```

## alpha_num

> The field under validation must be entirely alpha-numeric characters.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-alpha-num)

```php
$form->add('text')
    ->withRules(['alpha_num' => 'alpha_num'])
    ->save();
```

## array

> The field under validation must be a PHP array.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-array)

```php
$form->add('text')
    ->withRules(['array' => 'array'])
    ->save();
```

## bail

> Stop running validation rules after the first validation failure.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-bail)

```php
$form->add('text')
    ->withRules(['bail' => 'bail'])
    ->save();
```

## before:date

> The field under validation must be a value preceding the given date. The dates will be passed into the PHP strtotime function. In addition, like the after rule, the name of another field under validation may be supplied as the value of date.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-before)

```php
$form->add('date')
    ->withRules(['before' => 'today'])
    ->save();
```

## before_or_equal:date

> The field under validation must be a value preceding or equal to the given date. The dates will be passed into the PHP strtotime function. In addition, like the after rule, the name of another field under validation may be supplied as the value of date.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-before-or-equal)

```php
$form->add('date')
    ->withRules(['before_or_equal' => 'today'])
    ->save();
```