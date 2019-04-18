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

```php
$form->add('text', 'input_name')
    ->withHtmlAttributes(['required' => 'required', 'maxlength' => 10])
    ->withRules(['required' => 'required', 'max' => 10])
    ->save();
```
**In HTML**

```html
<input type="text" name="input_name" maxlength="10" required="required"></input>
```
_You are free to implement the view the way you like. The snippet above is just an example._

## Add Select Input

```php
$form->add('select', 'select_test')
    ->withHtmlAttributes(['required' => 'required', 'title' => 'What is your favourite animal?'])
    ->withRules(['required' => 'required'])
    ->withOptions(
        ['title' => 'Cat', 'value' => 'cat'],
        ['title' => 'Dog', 'value' => 'dog'],
        ['title' => 'Bird', 'value' => 'bird']
    )
    ->save();
```
**In HTML**

```html
<select name="select_test" title="What is your favourite animal?" required>
    <option value="cat" title="Cat">Cat</option>
    <option value="dog" title="Dog">Dog</option>
    <option value="bird" title="Bird">Bird</option>
</select>
```
_You are free to implement the view the way you like. The snippet above is just an example._