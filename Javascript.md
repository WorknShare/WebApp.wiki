Our project is using [jQuery](https://jquery.com/).

## AlertBuilder ##

This script is allows to create animated alerts on the view. They will disappear after 5 seconds.

### How to use ###

First, include the script in your view. Learn more about views and available sections [here](https://bitbucket.org/worknshare/worknshare-web-app/wiki/Views).

```html
@section('scripts')
<script type="text/javascript" src="{{ asset('js/alertbuilder.js') }}"></script>
<!-- Other scripts -->
@endesction
```

The script provides a single function : `$.alert(type, message)`.

**Available types:** `error`, `warning`, `info`, `success`.  

**Examples:**  


```
#!js

$.alert('error', 'Sorry, an error occurred.');
$.alert('warning', 'Be careful!');
$.alert('info', 'Learn more about this on the wiki.');
$.alert('success', 'Resource successfully created!');
```

## AjaxManagedResources ##

This script allows to quickly setup a page handling an [Ajax managed resource](https://bitbucket.org/worknshare/worknshare-web-app/wiki/Ajax%20managed%20resources).

### How to use ###

First, include the script in your view. Learn more about views and available sections [here](https://bitbucket.org/worknshare/worknshare-web-app/wiki/Views). This script requires AlertBuilder in order to work.

```html
@section('scripts')
<script type="text/javascript" src="{{ asset('js/alertbuilder.js') }}"></script>
<script type="text/javascript" src="{{ asset('js/ajaxresource.js') }}"></script>
<!-- Other scripts -->
@endesction
```

Next you'll need to create an instance of AjaxManagedResource for the script to work with. Simply instantiate it with all its parameters.


```html
<script type="text/javascript">
  var manager = new AjaxResourceManager(
    'Resource created message',
    'Resource deleted message',
    'Resource modified message',
    'Error on deletion message',
    'Delete confirmation message',
    'value of the attribute name for the edit field',
    true /* clickable (optional, defaults to false) */
    );
</script>
```