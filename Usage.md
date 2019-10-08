## Shortcuts
[Create a Form](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#create-a-form) - [Add Input](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-input) - [Add Node After](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-node-after) - [Add Node at Rank](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-node-at-rank) - [Add Node Before](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-node-before) - [Get Label](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-label) - [Get Option](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-option) - [Get All Options](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-all-options) - [Get Node](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-node) - [Get All Nodes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-all-nodes) - [Disable All Inputs](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#disable-all-inputs) - [Enable All Inputs](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#enable-all-inputs) - [Form Request Validation](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#form-request-validation) - [API Resources](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#api-resources)

## Create a Form

Create a new form and save it in the database.

```php
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['name' => 'test', 'description' => 'Optional description'])
    ->method('post')
    ->action('/post_route')
    ->save();
```

**In HTML**

```html
<form method="post" action="/post_route">
</form>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Add Input

Add an input of type _text_ to the form. The input will automatically have a random name and id value assign to it.

```php
$form->add('text')->save();
```

Unless you specify a name and/or id yourself.

```php
$form->add('text')
    ->withHtmlAttributes(['name' => 'test', 'id' => 1])
    ->save();
```

**In HTML**

```html
<input type="text" name="test" id="1">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Add Node After

Add a new input after another node specified by a _key_ attribute.

```php
$form->addAfter('second_input', 'text')
    ->withHtmlAttributes(['name' => 'new_input'])
    ->save();
```

The _key_ attribute can either be an html attribute id, a name, or a value.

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

## Add Node at Rank

Add a new input at a specific rank in the nodes list.

```php
$form->addAtRank(2, 'text')
    ->withHtmlAttributes(['name' => 'new_input'])
    ->save();
```

**In HTML**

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

## Add Node Before

Add a new node before another one specified by a _key_ attribute.

```php
$form->addBefore('second_input', 'text')
    ->withHtmlAttributes(['name' => 'new_input'])
    ->save();
```

The key attribute can either be an html attribute id, a name, or a value.

**In HTML**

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

## Get Label

Get the input label.

```php
$label = $input->label()->first();

$label = $input->label;
```

The label method is an eloquent relationship, so you can use the shortcut accessing the property directly.

## Get Option

Get the option with the specified _key_ property.

```php
$option = $selectInput->option('id');
```

The key attribute can either be an html attribute id or value.

## Get All Options

Get the input options sorted by their position in the ranking.

```php
$options = $input->options();
```

## Get Node

Get the node with the specified _key_ property.

```php
$node = $form->node('id');
```

The key attribute can either be an html attribute id, name, or value.

## Get All Nodes

Get all the form nodes sorted by their position in the ranking.  
You can optionally filter them by their input type or even their node type.

```php
$form->nodes(); // all nodes unfiltered 

$form->nodes('inputs'); // all inputs

$form->nodes('siblings'); // all siblings

$form->nodes('text'); // all nodes of type text 
```

## Disable All Inputs

Disable all the form inputs.

```php
$form->disabled();
```

**In HTML**

```html
<!-- Before -->
<input type="text" name="first_input">
<input type="text" name="second_input">
<input type="text" name="third_input">

<!-- After -->
<input type="text" name="first_input" disabled>
<input type="text" name="second_input" disabled>
<input type="text" name="third_input" disabled>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Enable All Inputs

Enable all the form inputs.

```php
$form->enabled();
```

**In HTML**

```html
<!-- Before -->
<input type="text" name="first_input" disabled>
<input type="text" name="second_input" disabled>
<input type="text" name="third_input" disabled>

<!-- After -->
<input type="text" name="first_input">
<input type="text" name="second_input">
<input type="text" name="third_input">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Form Request Validation

Get the rules associated with the form in the array format expected by _Laravel_.

```php
$rules = $form->rules();
```

The returned rules array will have the following format : 

```php
[
    'input_name' => 'required|max:10',
    ...
]
```

You can use this method in the FormRequest _rules_ method

```php
/**
 * Get the validation rules that apply to the request.
 *
 * @return array
 */
public function rules()
{
    return $this->form->rules();
}
```

## API Resources

Easily transform all form and nodes model into JSON.

```php
$form->toApi();

$node->toApi();
```

Behind the scene, laravel-form-maker uses [Eloquent: API Resources](https://laravel.com/docs/6.x/eloquent-resources)