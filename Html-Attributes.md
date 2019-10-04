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
[accept](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#accept) - [accept-charset](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#accept-charset) - [alt](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#alt) - [autocomplete](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#autocomplete) - [autofocus](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#autofocus) - [capture](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#capture) - [checked](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#checked) - [class](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#class) - [cols](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#cols) - [data](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#data) - [disabled](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#disabled) - [enctype](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#enctype) - [for]() - [form]() - [height]() - [id]() - [max]() - [maxlength]() - [min]() - [minlength]() - [multiple]() - [name]() - [novalidate]() - [pattern]() - [placeholder]() - [readonly]() - [required]() - [role]() - [rows]() - [selected]() - [size]() - [spellcheck]() - [src]() - [step]() - [target]() - [title]() - [value]() - [width]()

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

## Min

Add min attribute.

```php
$form->add('number')
    ->withHtmlAttributes(['min' => 5])
    ->save();
```

## Minlength

Add minlength attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['minlength' => 5])
    ->save();
```

## Multiple

Add multiple attribute.

```php
$form->add('file')
    ->withHtmlAttributes(['multiple' => 'multiple'])
    ->save();
```

## Name

Add name attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['name' => 'new_text_name'])
    ->save();
```

## Novalidate

Add novalidate attribute.

```php
$form->fill(['name' => 'Test'])
    ->withHtmlAttributes(['novalidate' => 'novalidate'])
    ->save();
```

## Pattern

Add pattern attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['pattern' => '[A-Za-z]+'])
    ->save();
```

## Placeholder

Add placeholder attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['placeholder' => 'Placeholder message'])
    ->save();
```

## Readonly

Add readonly attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['readonly' => 'readonly'])
    ->save();
```

## Required

Add required attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['required' => 'required'])
    ->save();
```

## Role

Add role attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['role' => 'input'])
    ->save();
```

## Rows

Add rows attribute.

```php
$form->add('textarea')
    ->withHtmlAttributes(['rows' => 25])
    ->save();
```

## Selected

Add selected attribute.

```php
$form->add('select')
    ->addOption(['value' => 'option', 'text' => 'Option', 'selected' => 'selected'])
    ->save();
```

## Size

Add size attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['size' => 100])
    ->save();
```

## Spellcheck

Add spellcheck attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['spellcheck' => true])
    ->save();
```

## Src

Add src attribute.

```php
$form->add('image')
    ->withHtmlAttributes(['src' => '/media/examples/grapefruit-slice-332-332.jpg'])
    ->save();
```

## Step

Add step attribute.

```php
$form->add('number')
    ->withHtmlAttributes(['step' => 10])
    ->save();
```

## Target

Add target attribute.

```php
$form->fill(['name' => 'test'])
    ->withHtmlAttributes(['target' => '_blank'])
    ->save();
```

## Title

Add title attribute.

```php
$form->add('text')
    ->withHtmlAttributes(['title' => 'text title'])
    ->save();
```

## Width

Add width attribute.

```php
$form->add('image')
    ->withHtmlAttributes(['width' => 500])
    ->save();
```