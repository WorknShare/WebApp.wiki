## Provider ##

The macros are registered in _**HtmlMacrosServiceProvider.php**_ located in *app/Providers*.

## Form macros ##

### Control ###

**Name:** 'control'  
**Description:** Creates a form control of the given type, handling validation error messages.  
**Parameters:** (ordered)  

| Name                | Description                                           | Optionnal |
| ------------------- | ----------------------------------------------------- | --------- |
| `$type`             | The HTML type of control (ex.: 'text','email')        | No        |
| `$name`             | The value of the "name" attribute                     | No        |
| `$errors`           | The validation errors object (`$errors`)              | No        |
| `$value`            | The HTML "value" attribute                            | Yes       |
| `$placeholder`      | The HTML "placeholder" attribute                      | Yes       |
| `$label`            | Label text displayed next to the field                | Yes       |
| `$customAttributes` | Array of HTML attributes appended to the default ones | Yes       |
| `$customClass`      | String of classes appended to the default ones        | Yes       |  
  
**Examples:**

```
#!php

{!! Form::control('text', 'surname', $errors, old('surname')) !!}
{!! Form::control('text', 'surname', $errors, old('surname'), '', '', [], 'customClass') !!}
{!! Form::control('text', 'name', $errors, old('name'), 'Name', 'Name:', ["maxlength" => '255', "required" => "required"]) !!}
{!! Form::control('email', 'email', $errors, old('email'), 'Email', 'Email:', [], 'emailField') !!}
```

-----------------------

**Name:** 'controlWithIcon'  
**Description:** Creates a form control of the given type, handling validation error messages and showing a glyphicon.  
**Parameters:** (ordered)  

| Name                | Description                                           | Optionnal |
| ------------------- | ----------------------------------------------------- | --------- |
| `$type`             | The HTML type of control (ex.: 'text','email')        | No        |
| `$name`             | The value of the "name" attribute                     | No        |
| `$errors`           | The validation errors object (`$errors`)              | No        |
| `$value`            | The HTML "value" attribute                            | Yes       |
| `$placeholder`      | The HTML "value" attribute                            | Yes       |
| `$icon`             | Icon name (Glyphicon)                                 | Yes       |
| `$label`            | Label text displayed next to the field                | Yes       |
| `$customAttributes` | Array of HTML attributes appended to the default ones | Yes       |
| `$customClass`      | String of classes appended to the default ones        | Yes       |  
  
**Examples:**

```php
{!! Form::controlWithIcon('text', 'surname', $errors, old('surname'), '', 'glyphicon-font') !!}
{!! Form::controlWithIcon('text', 'surname', $errors, old('surname'), '', 'glyphicon-user','', [], 'customClass') !!}
{!! Form::controlWithIcon('text', 'name', $errors, old('name'), 'Name', 'glyphicon-user', 'Name:', ["maxlength" => '255', "required" => "required"]) !!}
{!! Form::controlWithIcon('email', 'email', $errors, old('email'), 'Email', 'glyphicon-envelope', 'Email:', [], 'emailField') !!}
```

*Note: You can find all the available glyphicons [here](https://getbootstrap.com/docs/3.3/components/).*

-----------------------

**Name:** 'timePicker'  
**Description:** Creates a bootstrap TimePicker, handling validation error messages. Needs a script to be working.  
**Parameters:** (ordered)  

| Name                | Description                                           | Optionnal |
| ------------------- | ----------------------------------------------------- | --------- |
| `$name`             | The value of the "name" attribute                     | No        |
| `$errors`           | The validation errors object (`$errors`)              | No        |
| `$label`            | Label text displayed next to the field                | No        |
  
**Example:**

```php
{!! Form::timePicker('hour_opening', $errors, 'Openning:') !!}
```

At the end of your view, add the following script:  
```php
@section('scripts')
<!-- bootstrap time picker -->
<script src="../../plugins/timepicker/bootstrap-timepicker.min.js"></script>
<script type="text/javascript">
$(function() {
	$('#hour_opening').timepicker({
	    	minuteStep: 1,
	      	showInputs: false,
	    	showSeconds: false,
        	showMeridian: false,
        	defaultTime: {!! empty(old('hour')) ? '"8:00"' : '"'.old('hour').'"' !!},
	});
});
</script>
@endsection
```
*Note: You can find more info about Timepicker [here](https://jdewit.github.io/bootstrap-timepicker/).*

-----------------------

**Name:** 'iCheckbox'  
**Description:** Creates a checkbox using iCheck, handling validation error messages. Needs a script to be working.   
**Parameters:** (ordered)  

| Name                | Description                                                                  | Optionnal |
| ------------------- | ---------------------------------------------------------------------------- | --------- |
| `$name`             | The value of the "name" attribute                                            | No        |
| `$text`             | The text shown next to the checkbox                                          | No        |
| `$errors`           | The validation errors object (`$errors`)                                     | No        |
| `$checked`          | Boolean if the checkbox should be checked or not. Unchecked by default.      | Yes       |
| `$customClass`      | String of classes appended to the default ones                               | Yes       |  

**Examples:**

```php
{!! Form::iCheckbox('someBoolean', 'Some Boolean', $errors, $resource->someBoolean) !!}
{!! Form::iCheckbox('someBoolean', 'Some Boolean', $errors, $resource->someBoolean, 'customClass otherCustomClass') !!}
```

At the end of your view, add the following script:  
```html
@section('scripts')
{!! iCheckScript() !!}
@endsection
```

The function `iCheckScript()` is a helper function.

*Note: You can find more info about iCheck [here](http://icheck.fronteed.com/).*

## HTML macros ##

**Name:** 'adminNavMenu'  
**Description:** Creates a menu item for the admin navigation menu (sidebar). Handles activeness according to the current route.  
**Parameters:** (ordered)  

| Name                | Description                                                   | Optionnal |
| ------------------- | ------------------------------------------------------------- | --------- |
| `$route`            | The route name to redirect to on click                        | No        |
| `$prefix`           | The prefix in route names for which the item should be active | No        |
| `$text`             | The text displayed in the item                                | No        |
| `$icon`             | Icon name (Font Awesome)                                      | Yes       |
  
**Examples:**

```php
{!! Html::adminNavMenu('admin.home', 'admin', 'Dashboard', 'fa-home') !!}
{!! Html::adminNavMenu('site.index', 'site', 'Sites', 'fa-map-marker') !!}
```

*Note: You can find all the available Font Awesome icon [here](https://fontawesome.com/icons).*

-----------------------

**Name:** 'badge'  
**Description:** Creates a Yes or No badge.  
**Parameters:**  

| Name                | Description                                                   | Optionnal |
| ------------------- | ------------------------------------------------------------- | --------- |
| `$yes`              | The state of the badge. Yes by default                        | No        |
  
**Examples:**

```php
{!! Html::badge($resource->someBoolean) !!}
{!! Html::badge() !!}
{!! Html::badge(true) !!}
{!! Html::badge(false) !!}
```

# Helpers #

The helper functions are written in `Helpers.php` located in *app/Http*.

| Function               | Parameters                       | Return                                         |
| ---------------------- | -------------------------------- | ---------------------------------------------- |
| `backoffice_role()`    | `$rank`: int ranging from 1 to 3 | String: name of the rank                       |
| `iCheckScript()`       | None                             | String: HTML tag containing iCheck script      |
| `iCheckRadioScript()`  | None                             | String: HTML tag containing iCheckRadio script |
| `getDay()`             | `$day`: int ranging from 0 to 6  | String: localized day of the week              |