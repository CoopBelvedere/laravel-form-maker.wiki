## Shortcuts
[Create a Form]() - [Add Input]()

## Create a Form

```
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['name' => 'Test', 'description' => 'Optional description'])
    ->withHtmlAttributes(['charset' => 'utf8', 'role' => 'form'])
    ->save();
```
`name` (string|required): The name of the created form.

`description` (string|optional): Optional description

**HTML Attributes Available**
* [Global Attributes]()
* [Charset]()
* [Enctype]()
* [Novalidate]()
* [Target]()
