## Add Html Attributes

You can add html attributes on all model using the _withHtmlAttributes_ method. It accepts an array of html attributes. However, not all models accept the same attributes. If an attribute is not supported by the model, it won't add it to the model attributes list.

```php
$form->withHtmlAttributes(['accept-charset' => ['utf8'], 'role' => 'form', 'id' => 'test'])
    ->save();
```

## Remove Html Attributes

You can remove html attributes on any model using the _removeHtmlAttributes_ method. It accepts an array of html attributes to be removed.

```php
$form->removeHtmlAttributes(['accept-charset', 'role', 'id'])
    ->save();
```

Alternatively, you can remove an attribute by passing a _null_ value to the _withHtmlAttributes_ method.

```php
$form->withHtmlAttributes(['accept-charset' => null, 'role' => null, 'id' => null])
    ->save();
```

## List of available attributes
[accept]() - [accept-charset]() - [alt]() - [autocomplete]() - [autofocus]() - [capture]() - [checked]() - [class]() - [cols]() - [data]() - [disabled]() - [enctype]() - [for]() - [form]() - [height]() - [id]() - [max]() - [maxlength]() - [min]() - [minlength]() - [multiple]() - [name]() - [novalidate]() - [pattern]() - [placeholder]() - [readonly]() - [required]() - [role]() - [rows]() - [selected]() - [size]() - [spellcheck]() - [src]() - [step]() - [target]() - [title]() - [value]() - [width]()

## Accept

Add accept attribute.

```php
$form->add('file')
    ->withHtmlAttributes(['accept' => ['image/png', 'image/jpeg']])
    ->save();
```

## Accept-charset

Add accept-charset attribute.

```php
$form->fill(['name' => 'test_accept_charset'])
    ->withHtmlAttributes(['accept-charset' => ['utf8', 'latin']])
    ->save();
```

## Alt

Add alt attribute.

```php
$form->add('image')
    ->withHtmlAttributes(['alt' => 'alt text'])
    ->save();
```

## Autocomplete

Add autocomplete attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['autocomplete' => 'name'])
    ->save();
```

## Autofocus

Add autofocus attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['autofocus' => 'autofocus'])
    ->save();
```

## Capture

Add capture attribute.

```php
$form->add('file')
    ->withHtmlAttributes(['capture' => 'environment'])
    ->save();
```

## Checked

Add checked attribute.

```php
$form->add('checkbox')
    ->withHtmlAttributes(['checked' => 'checked'])
    ->save();
```

## Class

Add class attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['class' => 'test'])
    ->save();
```

## Cols

Add cols attribute.

```php
$form->add('textarea')
    ->withHtmlAttributes(['cols' => 10])
    ->save();
```

## Data

Add data attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['data' => ['data-test', 'test']])
    ->save();
```

## Disabled

Add disabled attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['disabled' => 'disabled'])
    ->save();
```

## Enctype

Add enctype attribute.

```php
$form->fill(['name' => 'Enctype'])
    ->withHtmlAttributes(['enctype' => 'multipart/form-data'])
    ->save();
```

## Form

Add form attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['form' => '1'])
    ->save();
```

## Height

Add height attribute.

```php
$form->add('image')
    ->withHtmlAttributes(['height' => 100])
    ->save();
```

## Id

Add id attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['id' => 'id_of_input'])
    ->save();
```

## Max

Add max attribute.

```php
$form->add('number')
    ->withHtmlAttributes(['max' => 100])
    ->save();
```

## Maxlength

Add maxlength attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['maxlength' => 100])
    ->save();
```