_See the [Form Request Validation](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#form-request-validation) section to understand how to use those rules when validating a form request._

## Introduction

The rules service enable you to easily add [laravel validations](https://laravel.com/docs/6.x/validation) to your forms.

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

[accepted](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#accepted) - [active_url](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#active_url) - [after](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#afterdate) - [after_or_equal](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#after_or_equaldate) - [alpha](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#alpha) - [alpha_dash](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#alpha_dash) - [alpha_num](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#alpha_num) - [array](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#array) - [bail](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#bail) - [before](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#beforedate) - [before_or_equal](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#before_or_equaldate) - [between](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#betweenminmax) - [boolean](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#boolean) - [confirmed](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#confirmed) - [date](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#date) - [date_equals](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#date_equalsdate) - [date_format](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#date_formatformat) - [different](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#differentfield) - [digits](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#digitsvalue) - [digits_between](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#digits_betweenminmax) - [dimensions](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#dimensions) - [distinct](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#distinct) - [email](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#email) - [ends_with](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#ends_withfoobar) - [exists](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#existstablecolumn) - [file](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#file) - [filled](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#filled) - [greater_than](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#gtfield) - [greater_than_or_equal](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#gtefield) - [image](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#image) - [in](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#infoobar) - [in_array](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#in_arrayanotherfield) - [integer](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#integer) - [ip](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#ip) - [ipv4](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#ipv4) - [ipv6](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#ipv6) - [json](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#json) - [less_than](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#ltfield) - [less_than_or_equal](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#ltefield) - [max](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#maxvalue) - [mimetypes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#mimetypestextplain) - [mimes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#mimesfoobar) - [min](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#minvalue) - [not_in](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#not_infoobar) - [not_regex](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#not_regexpattern) - [nullable](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#nullable) - [numeric](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#numeric) - [present](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#present) - [regex](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#regexpattern) - [required](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required) - [required_if](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required_ifanotherfieldvalue) - [required_unless](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required_unlessanotherfieldvalue) -  [required_with](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required_withfoobar) - [required_with_all](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required_with_allfoobar) - [required_without](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required_withoutfoobar) - [required_without_all](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#required_without_allfoobar) - [same](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#samefield) - [size](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#sizevalue) - [sometimes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#conditionally-adding-rules) - [starts_with](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#starts_withfoobar) - [string](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#string) - [timezone](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#timezone) - [unique](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#uniquetablecolumnexceptidcolumn) - [url](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#url) - [uuid](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Rules#uuid)

 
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

## between:min,max

> The field under validation must have a size between the given min and max. Strings, numerics, arrays, and files are evaluated in the same fashion as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-between)

```php
$form->add('number')
    ->withRules(['between' => [1, 10]])
    ->save();
```

## boolean

> The field under validation must be able to be cast as a boolean. Accepted input are true, false, 1, 0, "1", and "0".

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-boolean)

```php
$form->add('radio')
    ->withRules(['boolean' => 'boolean'])
    ->save();
```

## confirmed

> The field under validation must have a matching field of foo_confirmation. For example, if the field under validation is password, a matching password_confirmation field must be present in the input.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-confirmed)

```php
$form->add('password')
    ->withRules(['confirmed' => 'confirmed'])
    ->save();
```

## date

> The field under validation must be a valid, non-relative date according to the strtotime PHP function.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-date)

```php
$form->add('date')
    ->withRules(['date' => 'date'])
    ->save();
```

## date_equals:date

> The field under validation must be equal to the given date. The dates will be passed into the PHP strtotime function.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-date-equals)

```php
$form->add('date')
    ->withRules(['date_equals' => 'today'])
    ->save();
```

## date_format:format

> The field under validation must match the given format. You should use either date or date_format when validating a field, not both. This validation rule supports all formats supported by PHP's DateTime class.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-date-format)

```php
$form->add('date')
    ->withRules(['date_format' => 'Y/M/d'])
    ->save();
```

## different:field

> The field under validation must have a different value than field.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-different)

```php
$form->add('text')
    ->withRules(['different' => 'field'])
    ->save();
```

## digits:value

> The field under validation must be numeric and must have an exact length of value.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-digits)

```php
$form->add('number')
    ->withRules(['digits' => 10])
    ->save();
```

## digits_between:min,max

> The field under validation must have a length between the given min and max.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-digits-between)

```php
$form->add('number')
    ->withRules(['digits_between' => [0, 10]])
    ->save();
```

## dimensions

> The file under validation must be an image meeting the dimension constraints as specified by the rule's parameters

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-dimensions)

```php
$form->add('image')
    ->withRules(['dimensions' => ['min_width=100', 'min_height=200']])
    ->save();
```

## distinct

> When working with arrays, the field under validation must not have any duplicate values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-distinct)

```php
$form->add('text')
    ->withRules(['distinct' => 'distinct'])
    ->save();
```

## email

> The field under validation must be formatted as an e-mail address. 

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-email)

```php
$form->add('email')
    ->withRules(['email' => 'email'])
    ->save();
```

## ends_with:foo,bar,...

> The field under validation must end with one of the given values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-ends-with)

```php
$form->add('text')
    ->withRules(['ends_with' => ['foo', 'bar']])
    ->save();
```

## exists:table,column

> The field under validation must exist on a given database table.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-exists)

```php
$form->add('text')
    ->withRules(['exists' => ['table', 'column']])
    ->save();
```

## file

> The field under validation must be a successfully uploaded file.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-file)

```php
$form->add('image')
    ->withRules(['file' => 'file'])
    ->save();
```

## filled

> The field under validation must not be empty when it is present.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-filled)

```php
$form->add('text')
    ->withRules(['filled' => 'filled'])
    ->save();
```

## gt:field

> The field under validation must be greater than the given field. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-gt)

```php
$form->add('number')
    ->withRules(['greater_than' => 100])
    ->save();
```

## gte:field

> The field under validation must be greater than or equal to the given field. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-gte)

```php
$form->add('number')
    ->withRules(['greater_than_or_equal' => 100])
    ->save();
```

## image

> The file under validation must be an image (jpeg, png, bmp, gif, svg, or webp)

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-image)

```php
$form->add('file')
    ->withRules(['image' => 'image'])
    ->save();
```

## in:foo,bar,...

> The field under validation must be included in the given list of values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-in)

```php
$form->add('text')
    ->withRules(['in' => ['dog', 'cat', 'bird']])
    ->save();
```

## in_array:anotherfield.*

> The field under validation must exist in anotherfield's values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-in-array)

```php
$form->add('text')
    ->withRules(['in_array' => ['anotherfield.*']])
    ->save();
```

## integer

> The field under validation must be an integer.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-integer)

```php
$form->add('number')
    ->withRules(['integer' => 'integer'])
    ->save();
```

## ip

> The field under validation must be an IP address.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-ip)

```php
$form->add('text')
    ->withRules(['ip' => 'ip'])
    ->save();
```

## ipv4

> The field under validation must be an IPv4 address.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-ip)

```php
$form->add('text')
    ->withRules(['ipv4' => 'ipv4'])
    ->save();
```

## ipv6

> The field under validation must be an IPv6 address.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-ip)

```php
$form->add('text')
    ->withRules(['ipv6' => 'ipv6'])
    ->save();
```

## json

> The field under validation must be a valid JSON string.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-json)

```php
$form->add('text')
    ->withRules(['json' => 'json'])
    ->save();
```

## lt:field

> The field under validation must be less than the given field. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-lt)

```php
$form->add('number')
    ->withRules(['less_than' => 'field'])
    ->save();
```

## lte:field

> The field under validation must be less than or equal to the given field. The two fields must be of the same type. Strings, numerics, arrays, and files are evaluated using the same conventions as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-lte)

```php
$form->add('number')
    ->withRules(['less_than_or_equal' => 'field'])
    ->save();
```

## max:value

> The field under validation must be less than or equal to a maximum value. Strings, numerics, arrays, and files are evaluated in the same fashion as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-max)

```php
$form->add('number')
    ->withRules(['max' => 2019])
    ->save();
```

## mimetypes:text/plain,...

> The file under validation must match one of the given MIME types

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-mimetypes)

```php
$form->add('file')
    ->withRules(['mimetypes' => ['video/avi','video/mpeg','video/quicktime']])
    ->save();
```

## mimes:foo,bar,...

> The file under validation must have a MIME type corresponding to one of the listed extensions.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-mimes)

```php
$form->add('file')
    ->withRules(['mimes' => ['jpeg','bmp','png']])
    ->save();
```

## min:value

> The field under validation must have a minimum value. Strings, numerics, arrays, and files are evaluated in the same fashion as the size rule.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-min)

```php
$form->add('number')
    ->withRules(['min' => 1])
    ->save();
```

## not_in:foo,bar,...

> The field under validation must not be included in the given list of values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-not-in)

```php
$form->add('text')
    ->withRules(['not_in' => ['sprinkles', 'cherries']])
    ->save();
```

## not_regex:pattern

> The field under validation must not match the given regular expression.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-not-regex)

```php
$form->add('email')
    ->withRules(['not_regex' => '/^.+$/i'])
    ->save();
```

## nullable

> The field under validation may be null. This is particularly useful when validating primitive such as strings and integers that can contain null values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-nullable)

```php
$form->add('text')
    ->withRules(['nullable' => 'nullable'])
    ->save();
```

## numeric

> The field under validation must be numeric.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-numeric)

```php
$form->add('number')
    ->withRules(['numeric' => 'numeric'])
    ->save();
```

## present

> The field under validation must be present in the input data but can be empty.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-present)

```php
$form->add('text')
    ->withRules(['present' => 'present'])
    ->save();
```

## regex:pattern

> The field under validation must match the given regular expression.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-regex)

```php
$form->add('email')
    ->withRules(['regex' => '/^.+@.+$/i'])
    ->save();
```

## required

> The field under validation must be present in the input data and not empty.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required)

```php
$form->add('text')
    ->withRules(['required' => 'required'])
    ->save();
```

## required_if:anotherfield,value,...

> The field under validation must be present and not empty if the anotherfield field is equal to any value.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required-if)

```php
$form->add('text')
    ->withRules(['required_if' => ['anotherfield', 'value']])
    ->save();
```

## required_unless:anotherfield,value,...

> The field under validation must be present and not empty unless the anotherfield field is equal to any value.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required-unless)

```php
$form->add('text')
    ->withRules(['required_unless' => ['anotherfield', 'value']])
    ->save();
```

## required_with:foo,bar,...

> The field under validation must be present and not empty only if any of the other specified fields are present.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required-with)

```php
$form->add('text')
    ->withRules(['required_with' => ['foo', 'bar']])
    ->save();
```

## required_with_all:foo,bar,...

> The field under validation must be present and not empty only if all of the other specified fields are present.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required-with-all)

```php
$form->add('text')
    ->withRules(['required_with_all' => ['foo', 'bar']])
    ->save();
```

## required_without:foo,bar,...

> The field under validation must be present and not empty only when any of the other specified fields are not present.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required-without)

```php
$form->add('text')
    ->withRules(['required_without' => ['foo', 'bar']])
    ->save();
```

## required_without_all:foo,bar,...

> The field under validation must be present and not empty only when all of the other specified fields are not present.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-required-without-all)

```php
$form->add('text')
    ->withRules(['required_without_all' => ['foo', 'bar']])
    ->save();
```

## same:field

> The given field must match the field under validation.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-same)

```php
$form->add('text')
    ->withRules(['same' => 'field'])
    ->save();
```

## size:value

> The field under validation must have a size matching the given value. For string data, value corresponds to the number of characters. For numeric data, value corresponds to a given integer value. For an array, size corresponds to the count of the array. For files, size corresponds to the file size in kilobytes.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-size)

```php
$form->add('text')
    ->withRules(['size' => 10])
    ->save();
```

## Conditionally Adding Rules

> In some situations, you may wish to run validation checks against a field only if that field is present in the input array.

[Laravel docs](https://laravel.com/docs/6.x/validation#conditionally-adding-rules)

```php
$form->add('text')
    ->withRules(['sometimes' => 'sometimes'])
    ->save();
```

## starts_with:foo,bar,...

> The field under validation must start with one of the given values.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-starts-with)

```php
$form->add('text')
    ->withRules(['starts_with' => ['foo', 'bar']])
    ->save();
```

## string

> The field under validation must be a string. If you would like to allow the field to also be null, you should assign the nullable rule to the field.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-string)

```php
$form->add('text')
    ->withRules(['string' => 'string'])
    ->save();
```

## timezone

> The field under validation must be a valid timezone identifier according to the timezone_identifiers_list PHP function.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-timezone)

```php
$form->add('text')
    ->withRules(['timezone' => 'timezone'])
    ->save();
```

## unique:table,column,except,idColumn

> The field under validation must not exist within the given database table.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-unique)

```php
$form->add('text')
    ->withRules(['unique' => ['table','column','except','idColumn']])
    ->save();
```

## url

> The field under validation must be a valid URL.

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-url)

```php
$form->add('text')
    ->withRules(['url' => 'url'])
    ->save();
```

## uuid

> The field under validation must be a valid RFC 4122 (version 1, 3, 4, or 5) universally unique identifier (UUID).

[Laravel docs](https://laravel.com/docs/6.x/validation#rule-uuid)

```php
$form->add('text')
    ->withRules(['uuid' => 'uuid'])
    ->save();
```