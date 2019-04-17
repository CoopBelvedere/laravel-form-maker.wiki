## Shortcuts
[Create a Form]() - [Add Input]()

## Create a Form

```
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['name' => 'Test', 'description' => 'Optional description'])
    ->withHtmlAttributes(['charset' => 'utf8', 'role' => 'form'])
    ->method('post')
    ->action('/post_route')
    ->save();
```
`name` (string|required): The name of the created form.

`description` (string|optional): Optional description

## Add Input

```
$form->add('text', 'input_name')
    ->withHtmlAttributes(['required' => 'required', 'size' => 10])
    ->withRules(['required' => 'required', 'max' => 10])
    ->save();
```


