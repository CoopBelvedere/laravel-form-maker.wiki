## Shortcuts
[Create a Form]() - [Add Input]()

## Create a Form

```
$form = new \Chess\FormMaker\Models\Form\Form();

$form->fill(['title' => 'Test', 'description' => 'Optional description'])
    ->withHtmlProperties(['charset' => 'utf8', 'role' => 'form'])
    ->save();
```

Note that leaving the request body empty means that a room will be created with an automatically assigned name and no users.

`title` (string|required): Represents the name with which the room is identified. A room name must not be longer than 40 characters and can only contain lowercase letters, numbers, underscores and hyphens.

`description` (string|optional): Indicates if a room should be private or public. By default, it is private.


**HTML Attributes Available** 

