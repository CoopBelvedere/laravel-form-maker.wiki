## Introduction

The html attributes service give you the ability to easily add a comprehensive list of html5 attributes to your forms and nodes.

## Add Html Attributes

You can add html attributes on all model using the _withHtmlAttributes_ method. It accepts an array of html attributes. However, not all models accept the same attributes. If an attribute is not supported by the model, it won't add it to the model attributes list.

```php
$form->withHtmlAttributes(['accept-charset' => ['utf8'], 'role' => 'form', 'id' => 'test'])
    ->save();
```

This method is also available on nodes model.

```php
$node->withHtmlAttributes(['id' => 'test', 'class' => 'col-12'])
    ->save();
```

## Remove Html Attributes

You can remove html attributes on any model using the _removeHtmlAttributes_ method. It accepts an array of html attributes to be removed.

```php
$form->removeHtmlAttributes(['accept-charset', 'role', 'id'])
    ->save();
```

This method is also available on nodes model.

```php
$node->removeHtmlAttributes(['id', 'class'])
    ->save();
```

Alternatively, you can remove an attribute by passing a _null_ value to the _withHtmlAttributes_ method.

```php
$form->withHtmlAttributes(['accept-charset' => null, 'role' => null, 'id' => null])
    ->save();
```

## List of available attributes
[accept](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#accept) - [accept-charset](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#accept-charset) - [alt](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#alt) - [autocomplete](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#autocomplete) - [autofocus](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#autofocus) - [capture](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#capture) - [checked](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#checked) - [class](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#class) - [cols](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#cols) - [data](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#data) - [disabled](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#disabled) - [enctype](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#enctype) - [for](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#for) - [form](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#form) - [height](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#height) - [id](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#id) - [max](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#max) - [maxlength](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#maxlength) - [min](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#min) - [minlength](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#minlength) - [multiple](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#multiple) - [name](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#name) - [novalidate](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#novalidate) - [pattern](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#pattern) - [placeholder](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#placeholder) - [readonly](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#readonly) - [required](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#required) - [role](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#role) - [rows](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#rows) - [selected](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#selected) - [size](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#size) - [spellcheck](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#spellcheck) - [src](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#src) - [step](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#step) - [target](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#target) - [title](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#title) - [value](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#value) - [width](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Html-Attributes#width)

## Accept

> A string that defines the file types the file input should accept. This string is a comma-separated list of unique file type specifiers. Because a given file type may be identified in more than one manner, it's useful to provide a thorough set of type specifiers when you need files of a given format.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file#accept)

```php
$form->add('file')
    ->withHtmlAttributes(['accept' => ['image/png', 'image/jpeg']])
    ->save();
```

## Accept-charset

> A space- or comma-delimited list of character encodings that the server accepts. The browser uses them in the order in which they are listed. The default value, the reserved string "UNKNOWN", indicates the same encoding as that of the document containing the form element.
In previous versions of HTML, the different character encodings could be delimited by spaces or commas. In HTML5, only spaces are allowed as delimiters.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)

```php
$form->fill(['name' => 'test_accept_charset'])
    ->withHtmlAttributes(['accept-charset' => ['utf8', 'latin']])
    ->save();
```

## Alt

> Defines an alternative text description of the image. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img)

```php
$form->add('image')
    ->withHtmlAttributes(['alt' => 'alt text'])
    ->save();
```

## Autocomplete

> `autocomplete` attribute is available on <input> elements that take a text or numeric value as input, <textarea> elements, <select> elements, and <form> elements. autocomplete lets web developers specify what if any permission the user agent has to provide automated assistance in filling out form field values, as well as guidance to the browser as to the type of information expected in the field. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete)

```php
$form->add('text')
    ->withHtmlAttributes(['autocomplete' => 'name'])
    ->save();
```

## Autofocus

> A Boolean attribute which, if present, indicates that the input should automatically have focus when the page has finished loading (or when the <dialog> containing the element has been displayed).

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#autofocus)

```php
$form->add('text')
    ->withHtmlAttributes(['autofocus' => 'autofocus'])
    ->save();
```

## Capture

> A string that specifies which camera to use for capture of image or video data, if the accept attribute indicates that the input should be of one of those types. A value of user indicates that the user-facing camera and/or microphone should be used. A value of environment specifies that the outward-facing camera and/or microphone should be used. If this attribute is missing, the user agent is free to decide on its own what to do. If the requested facing mode isn't available, the user agent may fall back to its preferred default mode.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file#capture)

```php
$form->add('file')
    ->withHtmlAttributes(['capture' => 'environment'])
    ->save();
```

## Checked

> A Boolean attribute indicating whether or not this checkbox is checked by default (when the page loads). It does not indicate whether this checkbox is currently checked: if the checkbox’s state is changed, this content attribute does not reflect the change. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox#checked)

```php
$form->add('checkbox')
    ->withHtmlAttributes(['checked' => 'checked'])
    ->save();
```

## Class

> `class` global attribute is a space-separated list of the classes of the element. Classes allow CSS and Javascript to select and access specific elements via the class selectors or functions like the DOM method document.getElementsByClassName.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/class)

```php
$form->add('text')
    ->withHtmlAttributes(['class' => 'test'])
    ->save();
```

## Cols

> The visible width of the text control, in average character widths. If it is specified, it must be a positive integer. If it is not specified, the default value is 20.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea)

```php
$form->add('textarea')
    ->withHtmlAttributes(['cols' => 10])
    ->save();
```

## Data

> The data-* global attributes form a class of attributes called custom data attributes, that allow proprietary information to be exchanged between the HTML and its DOM representation by scripts.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/data-*)

```php
$form->add('text')
    ->withHtmlAttributes(['data' => ['data-test', 'test']])
    ->save();
```

## Disabled

> A Boolean attribute which, if present, indicates that the user should not be able to interact with the input. Disabled inputs are typically rendered with a dimmer color or using some other form of indication that the field is not available for use.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#disabled)

```php
$form->add('text')
    ->withHtmlAttributes(['disabled' => 'disabled'])
    ->save();
```

## Enctype

> Defines the content type of the form date when the method is POST.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)

```php
$form->fill(['name' => 'Enctype'])
    ->withHtmlAttributes(['enctype' => 'multipart/form-data'])
    ->save();
```

## For

> The id of a labelable form-related element in the same document as the <label> element. The first element in the document with an id matching the value of the for attribute is the labeled control for this label element, if it is a labelable element. If it is not labelable then the for attribute has no effect. If there are other elements which also match the id value, later in the document, they are not considered. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label)

```php
$form->add('label')
    ->withHtmlAttributes(['for' => 1])
    ->save();
```

## Form

> Indicates the form that is the owner of the element.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes)

```php
$form->add('text')
    ->withHtmlAttributes(['form' => '1'])
    ->save();
```

## Height

> A number specifying the height, in CSS pixels, at which to draw the image specified by the src attribute.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/image#height)

```php
$form->add('image')
    ->withHtmlAttributes(['height' => 100])
    ->save();
```

## Id

> `id` global attribute defines an identifier (ID) which must be unique in the whole document. Its purpose is to identify the element when linking (using a fragment identifier), scripting, or styling (with CSS).

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id)

```php
$form->add('text')
    ->withHtmlAttributes(['id' => 'id_of_input'])
    ->save();
```

## Max

> The maximum value to accept for this input. If the value entered into the element exceeds this, the element fails constraint validation. If the value of the max attribute isn't a number, then the element has no maximum value.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number#max)

```php
$form->add('number')
    ->withHtmlAttributes(['max' => 100])
    ->save();
```

## Maxlength

> The maximum number of characters (as UTF-16 code units) the user can enter into the text input. This must be an integer value 0 or higher. If no maxlength is specified, or an invalid value is specified, the text input has no maximum length. This value must also be greater than or equal to the value of minlength.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text#maxlength)

```php
$form->add('text')
    ->withHtmlAttributes(['maxlength' => 100])
    ->save();
```

## Min

> The minimum value to accept for this input. If the value of the element is less than this, the element fails constraint validation. If a value is specified for min that isn't a valid number, the input has no minimum value.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number#min)

```php
$form->add('number')
    ->withHtmlAttributes(['min' => 5])
    ->save();
```

## Minlength

> The minimum number of characters (as UTF-16 code units) the user can enter into the text input. This must be an non-negative integer value smaller than or equal to the value specified by maxlength. If no minlength is specified, or an invalid value is specified, the text input has no minimum length.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text#minlength)

```php
$form->add('text')
    ->withHtmlAttributes(['minlength' => 5])
    ->save();
```

## Multiple

> When the multiple Boolean attribute is specified, the file input allows the user to select more than one file.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file#multiple)

```php
$form->add('file')
    ->withHtmlAttributes(['multiple' => 'multiple'])
    ->save();
```

## Name

> A string specifying a name for the input control. This name is submitted along with the control's value when the form data is submitted, as well as with the owning <form> element's elements object.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#name)

```php
$form->add('text')
    ->withHtmlAttributes(['name' => 'new_text_name'])
    ->save();
```

## Novalidate

> This Boolean attribute indicates that the form is not to be validated when submitted. If this attribute is not specified (and therefore the form is validated), this default setting can be overridden by a formnovalidate attribute on a <button>, <input type="submit"> or <input type="image"> element belonging to the form.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)

```php
$form->fill(['name' => 'Test'])
    ->withHtmlAttributes(['novalidate' => 'novalidate'])
    ->save();
```

## Pattern

> The pattern attribute, when specified, is a regular expression that the input's value must match in order for the value to pass constraint validation. It must be a valid JavaScript regular expression, as used by the RegExp type, and as documented in our guide on regular expressions; the 'u' flag is specified when compiling the regular expression, so that the pattern is treated as a sequence of Unicode code points, instead of as ASCII. No forward slashes should be specified around the pattern text.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text#pattern)

```php
$form->add('text')
    ->withHtmlAttributes(['pattern' => '[A-Za-z]+'])
    ->save();
```

## Placeholder

> The placeholder attribute is a string that provides a brief hint to the user as to what kind of information is expected in the field. It should be a word or short phrase that demonstrates the expected type of data, rather than an explanatory message. The text must not include carriage returns or line feeds.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text#placeholder)

```php
$form->add('text')
    ->withHtmlAttributes(['placeholder' => 'Placeholder message'])
    ->save();
```

## Readonly

> A Boolean attribute which, if present, indicates that the user should not be able to edit the value of the input.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#readonly)

```php
$form->add('text')
    ->withHtmlAttributes(['readonly' => 'readonly'])
    ->save();
```

## Required

> A Boolean attribute which, if present, indicates that the user must specify a value for the input before the owning form can be submitted.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#required)

```php
$form->add('text')
    ->withHtmlAttributes(['required' => 'required'])
    ->save();
```

## Role

Multiple definitions.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/Row_Role)

```php
$form->add('text')
    ->withHtmlAttributes(['role' => 'input'])
    ->save();
```

## Rows

> The number of visible text lines for the control.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea)

```php
$form->add('textarea')
    ->withHtmlAttributes(['rows' => 25])
    ->save();
```

## Selected

> If present, this Boolean attribute indicates that the option is initially selected. If the <option> element is the descendant of a <select> element whose multiple attribute is not set, only one single <option> of this <select> element may have the selected attribute.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/option)

```php
$form->add('select')
    ->addOption()
    ->withHtmlAttributes(['selected' => 'selected'])
    ->withText(['Option'])
    ->save();
```

## Size

> The size attribute is a numeric value indicating how many characters wide the input field should be. The value must be a number greater than zero, and the default value is 20. Since character widths vary, this may or may not be exact and should not be relied upon to be so; the resulting input may be narrower or wider than the specified number of characters, depending on the characters and the font (font settings in use).

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text#size)

```php
$form->add('text')
    ->withHtmlAttributes(['size' => 100])
    ->save();
```

## Spellcheck

> `spellcheck` is a global attribute which is used to indicate whether or not to enable spell checking for an element. It can be used on any editable content.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text#spellcheck)

```php
$form->add('text')
    ->withHtmlAttributes(['spellcheck' => true])
    ->save();
```

## Src

> A string specifying the URL of the image file to display to represent the graphical submit button. When the user interacts with the image, the input is handled like any other button input.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/image#src)

```php
$form->add('image')
    ->withHtmlAttributes(['src' => '/media/examples/grapefruit-slice-332-332.jpg'])
    ->save();
```

## Step

> The step attribute is a number that specifies the granularity that the value must adhere to, or the special value any, which is described below. Only values which are equal to the basis for stepping (min if specified, value otherwise, and an appropriate default value if neither of those is provided) are valid.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number#step)


```php
$form->add('number')
    ->withHtmlAttributes(['step' => 10])
    ->save();
```

## Target

> A name or keyword indicating where to display the response that is received after submitting the form. In HTML 4, this is the name/keyword for a frame. In HTML5, it is a name/keyword for a browsing context (for example, tab, window, or inline frame).

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)

```php
$form->fill(['name' => 'test'])
    ->withHtmlAttributes(['target' => '_blank'])
    ->save();
```

## Title

> The title global attribute contains text representing advisory information related to the element it belongs to.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/title)

```php
$form->add('text')
    ->withHtmlAttributes(['title' => 'text title'])
    ->save();
```

## Value

> The content of this attribute represents the value to be submitted with the form, should this option be selected. If this attribute is omitted, the value is taken from the text content of the option element.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/option)

```php
$form->add('option')
    ->withHtmlAttributes(['value' => 'test'])
    ->save();
```

## Width

> A number indicating the width at which to draw the image, in CSS pixels.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/image#width)

```php
$form->add('image')
    ->withHtmlAttributes(['width' => 500])
    ->save();
```