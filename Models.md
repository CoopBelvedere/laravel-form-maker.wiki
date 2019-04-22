## Shortcuts
[Checkbox](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Models#checkbox) - [Color](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Models#color) - 

## Checkbox

> `<input>` elements of type checkbox are rendered by default as square boxes that are checked (ticked) when activated, like you might see in an official government paper form. They allow you to select single values for submission in a form (or not). 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input/checkbox)

```php
use Belvedere\FormMaker\Models\Form\Inputs\Checkbox;

$form->add('checkbox', 'new_input')
    ->withHtmlAttributes(['required' => 'required', 'checked' => 'checked'])
    ->save();
```

**In HTML**

```html
<input type="checkbox" name="new_input" checked required>
```

**Available Attributes**
* [checked]()
* [required]()

## Color

> `<input>` elements of type "color" provide a user interface element that lets a user specify a color, either by using a visual color picker interface or by entering the color into a text field in "#rrggbb" hexadecimal format. Only simple colors (with no alpha channel) are allowed. The values are compatible with CSS. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input/color)

```php
use Belvedere\FormMaker\Models\Form\Inputs\Color;

$form->add('color', 'new_input')
    ->withHtmlAttributes(['required' => 'required', 'autocomplete' => 'on', 'value' => '#e66465'])
    ->save();
```

**In HTML**

```html
<input type="color" name="new_input" value="#e66465" autocomplete="on" required>
```

**Available Attributes**
* [autocomplete]()
* [required]()

