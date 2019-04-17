## Shortcuts
[Create a Form]() - [Add Input]()

## Create a Form

Create a new form named _test_ with and save it in the database.

```php
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['name' => 'Test', 'description' => 'Optional description'])
    ->withHtmlAttributes(['charset' => 'utf8', 'role' => 'form'])
    ->method('post')
    ->action('/post_route')
    ->save();
```
`name` (string|required): The name of the created form.

`description` (string|optional): Optional description

**In HTML**

```html
<form method="post" action="/post_route" accept-charset="utf8" role="role">
</form>
```

## Add Input

Add an input of type text to the form with the name of _input_name_. The input accept only a text of maximum 10 characters and this validation happens in the front end and in the back end.

```
$form->add('text', 'input_name')
    ->withHtmlAttributes(['required' => 'required', 'maxlength' => 10])
    ->withRules(['required' => 'required', 'max' => 10])
    ->save();
```
**In HTML**

```html
<input type="text" name="input_name" maxlength="10" required="required"></input>
```
