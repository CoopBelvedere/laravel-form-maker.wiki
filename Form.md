## Shortcuts
[Create a Form]() - [Add Input]()

## Create a Form

```
$form = new \Belvedere\FormMaker\Models\Form\Form();

$form->fill(['title' => 'Test', 'description' => 'Optional description'])
    ->withHtmlAttributes(['charset' => 'utf8', 'role' => 'form'])
    ->save();
```
`title` (string|required): 

`description` (string|optional):

**HTML Attributes Available** 

