## Shortcuts
[Create a Form](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#create-a-form) - [Add Input](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-input) - [Add Select Input](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-select-input) - [Add Input After](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-input-after) - [Add Input at Rank](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-input-at-rank) - [Add Input Before](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-input-before) - [Get Input](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-input) - [Get All Inputs](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#get-all-inputs) - [Disable All Inputs](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#disable-all-inputs) - [Enable All Inputs](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#enable-all-inputs) - [Form Request Validation](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#form-request-validation) - [API Resources](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#api-resources) - [Add HTML Attributes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-html-attributes) - [Remove HTML Attributes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#remove-html-attributes) - [Add Validation Rules](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-validation-rules) - [Remove Validation Rules](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#remove-validation-rules)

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

_You are free to implement the view the way you like. The snippet above is just an example._

**API**

```php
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

Add an input of type _text_ to the form with the name of _new_input_.

```php
$form->add('text', 'new_input')->save();
```

**In HTML**

```html
<input type="text" name="new_input">
```

_You are free to implement the view the way you like. The snippet above is just an example._

**API**

```php
/**
 * Add an input to the parent model.
 *
 * @param string $type
 * @param string|null $name
 * @return Input
 * @throws \Exception
 */
public function add(string $type, ?string $name = null): Input
```

## Add Select Input

Add an input of type select to the form with the name of _new_input_. The select list has 3 options.

```php
$form->add('select', 'new_input')
    ->withOptions(
        ['title' => 'Cat', 'value' => 'cat'],
        ['title' => 'Dog', 'value' => 'dog'],
        ['title' => 'Bird', 'value' => 'bird']
    )
    ->save();
```

**In HTML**

```html
<select name="new_input">
    <option value="cat" title="Cat">Cat</option>
    <option value="dog" title="Dog">Dog</option>
    <option value="bird" title="Bird">Bird</option>
</select>
```

_You are free to implement the view the way you like. The snippet above is just an example._

**API**

```php
/**
 * Add an input to the parent model.
 *
 * @param string $type
 * @param string|null $name
 * @return Input
 * @throws \Exception
 */
public function add(string $type, ?string $name = null): Input

/**
 * Add options for the select input.
 *
 * @param array ...$options
 * @return Select
 * @throws \Exception
 */
public function withOptions(array ...$options): Select
```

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

**API**

```php
/**
 * Add an input after an other input.
 *
 * @param string $afterInputName
 * @param string $type
 * @param string|null $name
 * @return Input
 * @throws \Exception
 */
public function addAfter(string $afterInputName, string $type, ?string $name = null): Input
```

## Add Input at Rank

Add a new input at a specific rank in the inputs list.

```php
$form->addAtRank(2, 'text', 'new_input')->save();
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

**API**

```php
/**
 * Add an input at a specific rank in the ranking.
 *
 * @param int $rank
 * @param string $type
 * @param string|null $name
 * @return Input
 * @throws \Exception
 */
public function addAtRank(int $rank, string $type, ?string $name = null): Input
```

## Add Input Before

Add a new input before another one specified by it's _name_ attribute.

```php
$form->addBefore('second_input', 'text', 'new_input')->save();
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

**API**

```php
/**
 * Add an input before an other input.
 *
 * @param string $beforeInputName
 * @param string $type
 * @param string|null $name
 * @return Input
 * @throws \Exception
 */
public function addBefore(string $beforeInputName, string $type, ?string $name = null): Input
```

## Get Input

Get the input with the specified _name_ property.

```php
$form->getInput('new_input');
```

**API**

```php
/**
 * Get the input with the specified name property.
 *
 * @param string $name
 * @return Input|null
 * @throws \Exception
 */
public function getInput(string $name): ?Input
```

## Get All Inputs

Get all the inputs associated with the parent model sorted by their position in the ranking. You can optionally filter them by their input type.

```php
$form->inputs(); // all inputs unfiltered 

$form->inputs('text'); // all inputs of type text 
```

**API**

```php
/**
 * Get the model inputs sorted by their position in the ranking.
 *
 * @param string $type
 * @return \Illuminate\Support\Collection
 * @throws \Exception
 */
public function inputs(string $type = ''): Collection
```

## Disable All Inputs

Disable all the inputs associated with the parent model.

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

**API**

```php
/**
 * Disable all inputs.
 *
 * @return void
 * @throws \Exception
 */
public function disabled(): void
```

## Enable All Inputs

Enable all the inputs associated with the parent model.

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

**API**

```php
/**
 * Enable all inputs.
 *
 * @return void
 * @throws \Exception
 */
public function enabled(): void
```

## Form Request Validation

Get the rules associated with the form in the array format expected by _Laravel_.

```php
$form->rules();
```

**API**

```php
/**
 * Return the form inputs rules in a form request format.
 *
 * @return array
 * @throws \Exception
 */
public function rules(): array
```

## API Resources

Easily transform all form and inputs model into JSON.

```php
$form->toApi(); // Same has FormResource($form)

$input->toApi(); // Same has InputResource($input)
```

**API**

```php
/**
 * Transform the form to JSON.
 *
 * @return \Belvedere\FormMaker\Http\Resources\FormResource
 */
public function toApi(): FormResource

/**
 * Transform the input to JSON.
 *
 * @return \Belvedere\FormMaker\Http\Resources\InputResource
 */
public function toApi(): InputResource
```

## Add HTML Attributes

Easily add HTML attributes to a model. Both Form and Inputs have access to this method.

```php
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['name' => 'Test', 'description' => 'Optional description'])
        ->withHtmlAttributes(['charset' => 'utf8', 'role' => 'form'])
        ->method('post')
        ->action('/post_route')
        ->save();

$form->add('text', 'new_input')
        ->withHtmlAttributes(['required' => 'required', 'maxlength' => 10])
        ->save();
```

**In HTML**

```html
<form method="post" action="/post_route" accept-charset="utf8" role="form">
    <input type="text" name="new_input" maxlength="10" required="required">
</form>
```

_You are free to implement the view the way you like. The snippet above is just an example._

**API**

```php
/**
 * Mass assign html attributes to a model.
 *
 * @param array $attributes
 * @return Model
 */
public function withHtmlAttributes(array $attributes): Model
```

_A complete list of all the attributes available can be found [here]()._

## Remove HTML Attributes

Easily remove HTML attributes to a model. Both Form and Inputs have access to this method.
For the next example, we will start with the form in [Add HTML Attributes](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-html-attributes).

```php
$form->removeHtmlAttributes(['role'])->save();

$form->getInput('text_test')
    ->removeHtmlAttributes(['maxlength'])
    ->save();
```

**In HTML**

```html
<!-- Attribute 'role' is removed. -->
<form method="post" action="/post_route" accept-charset="utf8">
    <!-- Attribute 'maxlength' is removed. -->
    <input type="text" name="new_input" required="required">
</form>
```

_You are free to implement the view the way you like. The snippet above is just an example._

**Alternative approach**

Sometimes it's easier to use one function to cover both add and removal of attributes. Don't worry, _Form Maker_ got you covered. Just pass `null` in parameter to the attribute you want to remove to achieve the same result.

```php
$form->withHtmlAttributes(['role' => null])->save();

$form->getInput('text_test')
    ->withHtmlAttributes(['maxlength' => null])
    ->save();
```

**API**

```php
/**
 * Mass removal of html attributes to a model.
 *
 * @param array $attributes
 * @return Model
 */
public function removeHtmlAttributes(array $attributes): Model
```

## Add Validation Rules

Easily add validation rules to an input.

```php
$form->add('text', 'new_input')
        ->withRules(['required' => 'required', 'max' => 10])
        ->save();
```

**API**

```php
/**
 * Mass assign validation rules from an input.
 *
 * @param array $rules
 * @return Input
 */
public function withRules(array $rules): Input
```

_A complete list of all the validation rules available can be found [here]()._

## Remove Validation Rules

Easily remove validation rules to an input. For the next example, we will start with the input in [Add Validation Rules](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Usage#add-validation-rules).

```php
$form->getInput('new_input')->removeRules(['max'])->save();
```

**Alternative approach**

Sometimes it's easier to use one function to cover both add and removal of rules. Don't worry, _Form Maker_ got you covered. Just pass `null` in parameter to the rule you want to remove to achieve the same result.

```php
$form->getInput('new_input')->withRules(['max' => null])->save();
```

**API**

```php
/**
 * Mass removal of backend rules from an input.
 *
 * @param array $rules
 * @return Input
 */
public function removeRules(array $rules): Input
```