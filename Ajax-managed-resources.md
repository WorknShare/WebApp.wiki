## What is it ##

An Ajax managed resource is a simple resource made of only one string field and aimed to be fully controlled via Ajax. Some work have been done to make some reusable code in order to enable for creating new Ajax managed resources very quickly and easily. This guide will show you how to proceed.

## How to implement ##

### Controller and requests ###

**Routes:**  

A controller for an Ajax managed resource should not contain `create` and `edit` methods as the forms for creating a new resource and updating it are contained in the `index` and sent via Ajax.  
  
Route example:  

```php
<?php
Route::resource('resourcename', 'ResourceNameController', ['except' => ['create', 'edit']]);
```
  
**Responses:**  

For such resources, responses should be of JSON type. The view will update according to what's in the response.   

For a successful **creation**, the view will add a row in the table with the data received. It needs the id of the newly created resource, its text value, a CSRF token for the edition and deletion forms and an updated pagination. Your `store` method should look like that:  

```php
<?php
/**
 * Store a newly created resource in storage.
 *
 * @param  \App\Http\Requests\ResourceNameRequest $request
 * @return \Illuminate\Http\Response
 */
public function store(ResourceNameRequest $request)
{
    $resource = $this->resourceNameRepository->store($request->all());
    $links = $this->resourceNameRepository->getPaginate(10)->render();
    return response()->json([
        'id' => $resource->id,
        'description' => $resource->description,
        'token' => csrf_token(),
        'links' => $links->toHtml()
    ]);
}
```

For a successful **update**, the view expects to receive a `text` in the JSON response. This `text` will contain the new description for the updated resource.


```php

<?php
/**
 * Update the specified resource in storage.
 *
 * @param  \App\Http\Requests\ResourceNameRequest $request
 * @param  int  $id
 * @return \Illuminate\Http\Response
 */
public function update(ResourceNameRequest $request, $id)
{
    if(!is_numeric($id)) abort(404);
    $this->resourceNameRepository->update($id, $request->all());
    return response()->json([
        'text' => $request->description
    ]);
}
```
  
For a successful **destruction**, the view expects to receive an updated pagination for the current page, in order to bring the first resource of the next page to the current page for example. The view expects to receive an URL (for items controls in the updated pagination), the updated pagination controls, a CSRF token for the edition and deletion forms and the items in the updated pagination.


```php

<?php
/**
 * Remove the specified resource from storage.
 *
 * @param  int  $id
 * @return \Illuminate\Http\Response
 */
public function destroy($id)
{
    if(!is_numeric($id)) abort(404);
    $this->resourceNameRepository->destroy($id);

    $types = $this->resourceNameRepository->getPaginate(10);

    //Destroy route has the id of the destroyed resource at the end
    //Therefore you need to specify the route to use for the paginator
    $resources->setPath(route('resourcename.index'));
    $links = $resources->render();

    return response()->json([
        'url'        => route('resources.index'),
        'links'      => $links->toHtml(),
        'token'      => csrf_token(),
        'resources' => $resources->items()
    ]);
}
```

  

**Dealing with models whose the text field is not named `description` and the id field is not named `id`:**

The default name for the text field of Ajax managed resources is `description`. If your model uses another name for this column, use an alias for this column when selecting the data from the database.  
The same is true for the `id` column. The resources column names **must** be `id` and `description` for the view to work properly.


```php
<?php
$resources = $this->resourcesNameRepository->getPaginateSelect($this->amountPerPage,['name AS description', 'id_resource as id']);
```
  
 

**Request:**  
As Ajax managed resources are only made of one string field, a typical request for them have the folowing validation:  

```php
<?php
return [
    'description' => 'required|string|max:255'
];
```

Don't forget to authorize the request **only** if it's an Ajax one:  


```php
<?php
/**
 * Determine if the user is authorized to make this request.
 *
 * @return bool
 */
public function authorize()
{
    return $this->ajax();
}
```

### View ###

The component `ajax_managed_page` will create the full content of the `content` section. It has several parameters allowing to customize the routes used and the value of the `name` attribute among others.  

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

**This component should be the only element inside the `content` section.**  

Finally, import the need scripts and instantiate the AjaxResourceManager with the custom messages and the value of the `name` attribute.

```html
@section('scripts')
<script type="text/javascript" src="{{ asset('js/alertbuilder.js') }}"></script>
<script type="text/javascript" src="{{ asset('js/ajaxresource.js') }}"></script>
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
<!-- Other scripts -->
@endsection
```