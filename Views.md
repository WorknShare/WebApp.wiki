Views are located in `resources/views`.

Views are structured in the following way:  

* layouts.app
    * layouts.backoffice
        * partials.backoffice.navbar / partials.frontoffice.navbar
        * any content view in the backoffice
* layouts.app_public
    * layouts.frontoffice
        * partials.frontoffice.navbar
        * any content view in the frontoffice and landing pages

## Available sections ##

| Name             | Source view                                  | Description                              |
| ---------------- | -------------------------------------------- | ---------------------------------------- |
| `title`          | `layouts.app` / `layouts.app_public`         | Sets the tab title                       | 
| `css`            | `layouts.app` / `layouts.app_public`         | Used for page-specific css               |
| `scripts`        | `layouts.app` / `layouts.app_public`         | Used for page-specific js scripts        |
| `page_title`     | `layouts.backoffice` / `layouts.frontoffice` | Should contain the `components.header` and be handled in final views | 
| `breadcrumb_nav` | `layouts.backoffice` / `layouts.frontoffice` | Breadcrumb hierarchical navigation       |
| `content`        | `layouts.backoffice` / `layouts.frontoffice` | Page content (content of the main container) |

## Available components ##

**Name:** `components.header`    
**Description:** A header for any page with a title and and smaller description text.  
**Usage:**  

```html
@section('page_title')
	@component('components.header')
	  @slot('title')Page title @endslot
	  @slot('description')Smaller title @endslot
	@endcomponent
@endsection
```

-----------------------

**Name:** `components.ajax_managed_page`    
**Description:** A view for Ajax managed resource page. See the [related page](https://github.com/WorknShare/WebApp/wiki/Ajax-managed-resources) for more information.  
**Usage:**  

```html
@component('components.ajax_managed_page', [
  'routeStore' => 'resource.store',
  'routeUpdate' => 'resource.update',
  'routeDestroy' => 'resource.destroy',
  'routeShow' => 'resource.show (optional)',
  'placeholder' => 'Placeholder for the create field',
  'fieldName' => 'content of the name attribute for create and edit fields',
  'noResourceMessage' => 'Text to display when there is no resource',
  'resources' => $array_of_resources,
  'parentResourceId' => $idOfTheParentResource, /* Optional */
  'links' => $links,
  'canManage' => true /* Optional, should show the creation form and edit/delete buttons */
])
@endcomponent
```

## Structure ##
![view_backoffice.jpg](https://i.imgur.com/cjDekue.jpg)

**Purple:** `partials.backoffice.navbar` in section `navigation`. *Don't use.*  
**Orange:** section `content-wrapper`. *Don't use.*  
**Blue:** component `components.header` in section `page_title` (Should be handled in final views)  
**Red:** section `breadcrumb_nav` (Should be handled in final views)  
**Green:** section `content` (Should be handled in final views)

The frontoffice structure is the same but there is no sidebar. The purple part is using `partials.frontoffice.navbar` instead.