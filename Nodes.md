## Inputs
[Checkbox](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#checkbox) - [Color](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#color) - [Datalist](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#datalist) - [Date](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#date) - [Email](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#email) - [File](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#file) - [Image](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#image) - [Month](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#month) - [Number](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#number) - [Password](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#password) - [Radio](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#radio) - [Range](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#range) - [Search](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#search) - [Select](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#select) - [Tel](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#tel) - [Text](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#text) - [Textarea](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#textarea) - [Time](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#time) - [Url](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#url) - [Week](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#week)

## Siblings
[Label](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#label) - [Paragraph](https://github.com/CoopBelvedere/laravel-form-maker/wiki/Nodes#paragraph)

## Checkbox

> `<input>` elements of type checkbox are rendered by default as square boxes that are checked (ticked) when activated, like you might see in an official government paper form. They allow you to select single values for submission in a form (or not). 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input/checkbox)

```php
$form->add('checkbox')
    ->withHtmlAttributes(['id' => 'scales', 'name' => 'scales', 'checked' => 'checked'])
    ->saveAndFirst()
    ->addLabel('Scales');

$form->add('checkbox')
    ->withHtmlAttributes(['id' => 'horns', 'name' => 'horns'])
    ->saveAndFirst()
    ->addLabel('Horns');
```

**In HTML**

```html
<input type="checkbox" id="scales" name="scales" checked>
<label for="scales">Scales</label>

<input type="checkbox" id="horns" name="horns">
<label for="horns">Horns</label>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Color

> `<input>` elements of type "color" provide a user interface element that lets a user specify a color, either by using a visual color picker interface or by entering the color into a text field in "#rrggbb" hexadecimal format. Only simple colors (with no alpha channel) are allowed. The values are compatible with CSS. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input/color)

```php
$form->add('color')
    ->withHtmlAttributes(['id' => 'head', 'name' => 'head', 'value' => '#e66465'])
    ->saveAndFirst()
    ->addLabel('Head');

$form->add('color')
    ->withHtmlAttributes(['id' => 'body', 'name' => 'body', 'value' => '#f6b73c'])
    ->saveAndFirst()
    ->addLabel('Body');
```

**In HTML**

```html
<input type="color" id="head" name="head" value="#e66465">
<label for="head">Head</label>

<input type="color" id="body" name="Body" value="#f6b73c">
<label for="body">Body</label>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Datalist

> `<datalist>` element contains a set of `<option>` elements that represent the values available for other controls.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/datalist)

```php
$datalist = $form->add('datalist')
    ->withHtmlAttributes(['id' => 'ice-cream-flavors', 'name' => 'ice-cream-choice'])
    ->saveAndFirst();

$datalist->addLabel('Choose a flavor:');

$datalist->addOptions(
    ['value' => 'Chocolate'],
    ['value' => 'Coconut'],
    ['value' => 'Mint'],
    ['value' => 'Strawberry'],
    ['value' => 'Vanilla']
);
```

**In HTML**

```html
<label for="random_id_value">Choose a flavor:</label>
<input list="ice-cream-flavors" id="random_id_value" name="ice-cream-choice" />

<datalist id="ice-cream-flavors">
    <option value="Chocolate">
    <option value="Coconut">
    <option value="Mint">
    <option value="Strawberry">
    <option value="Vanilla">
</datalist>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Date

> `<input>` elements of type="date" create input fields that let the user enter a date, either with a textbox that validates the input or a special date picker interface.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/date)

```php
$form->add('date')
    ->withHtmlAttributes(['id' => 'start', 'name' => 'trip-start', 'value' => '2018-07-22', 'min' => '2018-01-01', 'max' => '2018-12-31'])
    ->saveAndFirst()
    ->addLabel('Start date:');
```

**In HTML**

```html
<label for="start">Start date:</label>
<input type="date" id="start" name="trip-start" value="2018-07-22" min="2018-01-01" max="2018-12-31">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Email

> `<input>` elements of type email are used to let the user enter and edit an e-mail address, or, if the multiple attribute is specified, a list of e-mail addresses.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/email)

```php
$form->add('email')
    ->withHtmlAttributes(['required' => 'required', 'id' => 'email', 'name' => 'test', 'pattern' => '.+@globex.com', 'size' => 30])
    ->saveAndFirst()
    ->addLabel('Enter your globex.com email:');
```

**In HTML**

```html
<label for="email">Enter your globex.com email:</label>
<input type="email" id="email" name="test" pattern=".+@globex.com" size="30" required>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## File

> `<input>` elements with type="file" let the user choose one or more files from their device storage. Once chosen, the files can be uploaded to a server using form submission, or manipulated using JavaScript code and the File API.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file)

```php
$form->add('file')
    ->withHtmlAttributes(['id' => 'avatar', 'name' => 'avatar', 'accept' => ['image/png', 'image/jpeg']])
    ->saveAndFirst()
    ->addLabel('Choose a profile picture:');
```

**In HTML**

```html
<label for="avatar">Choose a profile picture:</label>
<input type="file" id="avatar" name="avatar" accept="image/png, image/jpeg">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Image

> `<input>` elements of type image are used to create graphical submit buttons, i.e. submit buttons that take the form of an image rather than text.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/image)

```php
$form->add('image')
    ->withHtmlAttributes(['id' => 'image', 'name' => 'image', 'alt' => 'Login', 'src' => '/media/examples/login-button.png'])
    ->save();
```

**In HTML**

```html
<input type="image" id="image" name="image" alt="Login" src="/media/examples/login-button.png">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Month

> `<input>` elements of type month create input fields that let the user enter a month and year allowing a month and year to be easily entered. The value is a string whose value is in the format "YYYY-MM", where YYYY is the four-digit year and MM is the month number.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/month)

```php
$form->add('month')
    ->withHtmlAttributes(['id' => 'start', 'name' => 'start', 'min' => '2018-03', 'value' => '2018-05'])
    ->saveAndFirst()
    ->addLabel('Start month:');
```

**In HTML**

```html
<label for="start">Start month:</label>
<input type="month" id="start" name="start" min="2018-03" value="2018-05">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Number

> `<input>` elements of type number are used to let the user enter a number. They include built-in validation to reject non-numerical entries. The browser may opt to provide stepper arrows to let the user increase and decrease the value using their mouse or by simply tapping with a fingertip.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number)

```php
$form->add('number')
    ->withHtmlAttributes(['id' => 'tentacles', 'name' => 'tentacles', 'min' => 10, 'max' => 100])
    ->saveAndFirst()
    ->addLabel('Number of tentacles (10-100):');
```

**In HTML**

```html
<label for="tentacles">Number of tentacles (10-100):</label>
<input type="number" id="tentacles" name="tentacles" min="10" max="100">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Password

> `<input>` elements of type password provide a way for the user to securely enter a password. The element is presented as a one-line plain text editor control in which the text is obscured so that it cannot be read, usually by replacing each character with a symbol such as the asterisk ("*") or a dot ("•"). This character will vary depending on the user agent and OS.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/password)

```php
$form->add('password')
    ->withHtmlAttributes(['id' => 'pass', 'name' => 'password', 'minlength' => 8, 'required' => 'required'])
    ->saveAndFirst()
    ->addLabel('Password (8 characters minimum):');
```

**In HTML**

```html
<label for="pass">Password (8 characters minimum):</label>
<input type="password" id="pass" name="password" minlength="8" required>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Radio

> `<input>` elements of type radio are generally used in radio groups—collections of radio buttons describing a set of related options. Only one radio button in a given group can be selected at the same time. Radio buttons are typically rendered as small circles, which are filled or highlighted when selected.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/radio)

```php
$form->add('radio')
    ->withHtmlAttributes(['id' => 'huey', 'name' => 'drone', 'value' => 'huey', 'checked' => 'checked'])
    ->saveAndFirst()
    ->addLabel('Huey');

$form->add('radio')
    ->withHtmlAttributes(['id' => 'dewey', 'name' => 'drone', 'value' => 'dewey'])
    ->saveAndFirst()
    ->addLabel('Dewey');

$form->add('radio')
    ->withHtmlAttributes(['id' => 'louie', 'name' => 'drone', 'value' => 'louie'])
    ->saveAndFirst()
    ->addLabel('Louie');
```

**In HTML**

```html
<input type="radio" id="huey" name="drone" value="huey" checked>
<label for="huey">Huey</label>

<input type="radio" id="dewey" name="drone" value="dewey">
<label for="dewey">Dewey</label>

<input type="radio" id="louie" name="drone" value="louie">
<label for="louie">Louie</label>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Range

> `<input>` elements of type range let the user specify a numeric value which must be no less than a given value, and no more than another given value. The precise value, however, is not considered important. This is typically represented using a slider or dial control rather than a text entry box like the number input type. Because this kind of widget is imprecise, it shouldn't typically be used unless the control's exact value isn't important.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/range)

```php
$form->add('range')
    ->withHtmlAttributes(['id' => 'volume', 'name' => 'volume', 'min' => 0, 'max' => 11])
    ->saveAndFirst()
    ->addLabel('Volume');
```

**In HTML**

```html
<input type="range" id="start" name="volume" min="0" max="11">
<label for="volume">Volume</label>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Search

> `<input>` elements of type search are text fields designed for the user to enter search queries into. These are functionally identical to text inputs, but may be styled differently by the user agent. 

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/search)

```php
$form->add('search')
    ->withHtmlAttributes(['id' => 'site-search', 'name' => 'q'])
    ->saveAndFirst()
    ->addLabel('Search the site:');
```

**In HTML**

```html
<label for="site-search">Search the site:</label>
<input type="search" id="site-search" name="q">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Select

> The HTML `<select>` element represents a control that provides a menu of options:

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select)

```php
$select = $form->add('select')
    ->withHtmlAttributes(['id' => 'pet-select', 'name' => 'pets'])
    ->saveAndFirst();

$select->addLabel('Choose a pet:');

$select->addOptions(
    ['value' => '', 'text' => '--Please choose an option--'],
    ['value' => 'dog', 'text' => 'Dog'],
    ['value' => 'cat', 'text' => 'Cat'],
    ['value' => 'hamster', 'text' => 'Hamster'],
    ['value' => 'parrot', 'text' => 'Parrot'],
    ['value' => 'spider', 'text' => 'Spider'],
    ['value' => 'goldfish', 'text' => 'Goldfish']
);
```

**In HTML**

```html
<label for="pet-select">Choose a pet:</label>

<select name="pets" id="pet-select">
    <option value="">--Please choose an option--</option>
    <option value="dog">Dog</option>
    <option value="cat">Cat</option>
    <option value="hamster">Hamster</option>
    <option value="parrot">Parrot</option>
    <option value="spider">Spider</option>
    <option value="goldfish">Goldfish</option>
</select>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Tel

> `<input>` elements of type tel are used to let the user enter and edit a telephone number. Unlike <input type="email"> and <input type="url"> , the input value is not automatically validated to a particular format before the form can be submitted, because formats for telephone numbers vary so much around the world.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/tel)

```php
$form->add('tel')
    ->withHtmlAttributes(['id' => 'phone', 'name' => 'phone', 'pattern' => '[0-9]{3}-[0-9]{3}-[0-9]{4}', 'required' => 'required'])
    ->saveAndFirst()
    ->addLabel('Enter your phone number:');
```

**In HTML**

```html
<label for="phone">Enter your phone number:</label>
<input type="tel" id="phone" name="phone" pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}" required>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Text

> `<input>` elements of type text create basic single-line text fields.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text)

```php
$form->add('text')
    ->withHtmlAttributes(['id' => 'name', 'name' => 'name', 'required' => 'required', 'minlength' => 4, 'maxlength' => 8, 'size' => 10])
    ->saveAndFirst()
    ->addLabel('Name (4 to 8 characters):');
```

**In HTML**

```html
<label for="name">Name (4 to 8 characters):</label>
<input type="text" id="name" name="name" required minlength="4" maxlength="8" size="10">
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Textarea

> `<textarea>` element represents a multi-line plain-text editing control, useful when you want to allow users to enter a sizeable amount of free-form text, for example a comment on a review or feedback form.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea)

```php
$form->add('textarea')
    ->withHtmlAttributes(['id' => 'story', 'name' => 'story', 'rows' => 5, 'cols' => 33])
    ->withText('It was a dark and stormy night...')
    ->saveAndFirst()
    ->addLabel('Tell us your story:');
```

**In HTML**

```html
<label for="story">Tell us your story:</label>
<textarea id="story" name="story" rows="5" cols="33">
    It was a dark and stormy night...
</textarea>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Time

> `<input>` elements of type time create input fields designed to let the user easily enter a time (hours and minutes, and optionally seconds).

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/time)

```php
$form->add('time')
    ->withHtmlAttributes(['id' => 'appt', 'name' => 'appt', 'min' => '09:00', 'max' => '18:00', 'required' => 'required'])
    ->saveAndFirst()
    ->addLabel('Choose a time for your meeting:');
```

**In HTML**

```html
<label for="appt">Choose a time for your meeting:</label>
<input type="time" id="appt" name="appt" min="09:00" max="18:00" required>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Url

> `<input>` elements of type url are used to let the user enter and edit a URL.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/url)

```php
$form->add('url')
    ->withHtmlAttributes(['id' => 'url', 'name' => 'url', 'placeholder' => 'https://example.com', 'pattern' => 'https://.*', 'required' => 'required', 'size' => 30])
    ->saveAndFirst()
    ->addLabel('Enter an https:// URL:');
```

**In HTML**

```html
<label for="url">Enter an https:// URL:</label>
<input type="url" name="url" id="url" placeholder="https://example.com" pattern="https://.*" size="30" required>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Week

> `<input>` elements of type week create input fields allowing easy entry of a year plus the ISO 8601 week number during that year (i.e., week 1 to 52 or 53).

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/week)

```php
$form->add('week')
    ->withHtmlAttributes(['id' => 'camp-week', 'name' => 'week', 'required' => 'required', 'min' => '2018-W18', 'max' => '2018-W26'])
    ->saveAndFirst()
    ->addLabel('Choose a week in May or June:');
```

**In HTML**

```html
<label for="week">Choose a week in May or June:</label>
<input type="week" name="week" id="camp-week" min="2018-W18" max="2018-W26" required>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Label

> `<label>` element represents a caption for an item in a user interface.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label)

```php
$form->add('label')
    ->withHtmlAttributes(['for' => 'cheese'])
    ->withText('Do you like cheese?')
    ->save();
```

it's worth noting that most of the times, you will add label has a sibling element to an input. Like you can see with the inputs example above.

**In HTML**

```html
<label for="cheese">Do you like cheese?</label>
```

_You are free to implement the view the way you like. The snippet above is just an example._

## Paragraph

> `<p>` element represents a paragraph. Paragraphs are usually represented in visual media as blocks of text separated from adjacent blocks by blank lines and/or first-line indentation, but HTML paragraphs can be any structural grouping of related content, such as images or form fields.

[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p)

```php
$form->add('paragraph')
    ->withText('Some species live in houses where they hunt insects attracted by artificial light.')
    ->save();
```

**In HTML**

```html
<p>Some species live in houses where they hunt insects attracted by artificial light.</p>
```

_You are free to implement the view the way you like. The snippet above is just an example._