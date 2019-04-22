## Shortcuts
[Checkbox]() - 

## Checkbox

> `<input>` elements of type checkbox are rendered by default as square boxes that are checked (ticked) when activated, like you might see in an official government paper form. They allow you to select single values for submission in a form (or not). 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input/checkbox)

```php
$form->add('checkbox', 'new_input')
    ->withHtmlAttributes(['required' => 'required', 'checked' => 'checked'])
    ->save();
```

**In HTML**

```html
<input type="checkbox" name="new_input" checked required>
```

**Available Attributes**
* [required]()
* [checked]()

