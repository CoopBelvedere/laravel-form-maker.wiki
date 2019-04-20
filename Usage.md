## Shortcuts
[Create a Form]() - [Add Input]()

## Create a Form

Create a new form and save it in the database.

```php
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['name' => $name, 'description' => $description])
    ->method('post')
    ->action('/post_route')
    ->save();
```
`name` (string|required): The name of the created form.

`description` (string|optional): Optional description.

**In HTML**

```html
<form method="post" action="/post_route">
</form>
```
**API**

```php
namespace Belvedere\FormMaker\Models\Form;

/**
 * Specifies the form http method.
 *
 * @param string $method
 * @return Form
 */
public function method(string $method): Form

/**
 * Specifies the form url action.
 *
 * @param string $action
 * @return Form
 */
public function action(string $action): Form
```

## Add Input

Add an input of type text to the form with the name of _input_name_. The input accept only a text of maximum 10 characters and is required. The rules are validated in the front end and in the back end.

```php
@param string $type
@param string|null $name
@return Input

public function add(string $type, ?string $name = null): Input
```

**Example**

```php
$form->add('text', 'new_input')->save();
```

```html
<input type="text" name="new_input">
```
_You are free to implement the view the way you like. The snippet above is just an example._

## Add Select Input

Add an input of type select to the form with the name of _select_test_. The select list has 3 options and his required. The rules are validated in the front end and in the back end.

```php
$form->add('select', $name)
    ->withHtmlAttributes(['required' => 'required', 'title' => 'What is your favourite animal?'])
    ->withRules(['required' => 'required'])
    ->withOptions(
        ['title' => 'Cat', 'value' => 'cat'],
        ['title' => 'Dog', 'value' => 'dog'],
        ['title' => 'Bird', 'value' => 'bird']
    )
    ->save();
```
`name` (string|optional): The name of the new input. A random name is associated if empty.

**In HTML**

```html
<select name="$name" title="What is your favourite animal?" required>
    <option value="cat" title="Cat">Cat</option>
    <option value="dog" title="Dog">Dog</option>
    <option value="bird" title="Bird">Bird</option>
</select>
```
_You are free to implement the view the way you like. The snippet above is just an example._

## Add Input After

Add a new input after another one specified by it's _name_ attribute.

```php
$form->addAfter('second_input', 'text', 'new_input')->save();
```
**In HTML**

```html
<!-- Before -->
<input type="text" name="first_input">
<input type="text" name="second_input">
<input type="text" name="third_input">

<!-- After -->
<input type="text" name="first_input">
<input type="text" name="second_input">
<input type="text" name="new_input"> <!-- Inserted here. -->
<input type="text" name="third_input">
```
_You are free to implement the view the way you like. The snippet above is just an example._

## Add Input At Rank

Add a new input at a specific rank in the inputs list.

```php
@param int $rank
@param string $type
@param string|null $name
@return Input

public function addAtRank(int $rank, string $type, ?string $name = null): Input
```

**Example**

```php
$form->addAtRank(2, 'text', 'new_input')->save();
```

```html
<!-- Before -->
<input type="text" name="first_input">
<input type="text" name="second_input">
<input type="text" name="third_input">

<!-- After -->
<input type="text" name="first_input">
<input type="text" name="new_input"> <!-- Inserted here. -->
<input type="text" name="second_input">
<input type="text" name="third_input">
```
_You are free to implement the view the way you like. The snippet above is just an example._

## Add Input Before

Add a new input before another one specified by it's _name_ attribute. Return the new input model.

```php
@param string $beforeInputName
@param string $type
@param string|null $name
@return Input

public function addBefore(string $beforeInputName, string $type, ?string $name = null): Input
```

**Example**

```php
$form->addBefore('second_input', 'text', 'new_input')->save();
```

```html
<!-- Before -->
<input type="text" name="first_input">
<input type="text" name="second_input">
<input type="text" name="third_input">

<!-- After -->
<input type="text" name="first_input">
<input type="text" name="new_input"> <!-- Inserted here. -->
<input type="text" name="second_input">
<input type="text" name="third_input">
```
_You are free to implement the view the way you like. The snippet above is just an example._