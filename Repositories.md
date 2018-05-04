# Repositories #

The project is using the Repository Pattern. You can learn more about it [here](https://bosnadev.com/2015/03/07/using-repository-pattern-in-laravel-5/). Our implementation is different from the one in this article but the concept is the same. Instead of using interfaces, we are using a super-class `ResourceRepository` located in `app/Http/Repositories` alongside the other repositories.  
**Every repository must extend `ResourceRepository`.**  
  
**Artisan command to create a repository:** `php artisan make:repository NameRepository`  
The newly created repository will be located in the correct directory, `app/Http/Repositories`.  

You'll need to implement the `save()` function and replace the `Model` used in the constructor with the one you want to use.  

**Example:**  
You are working on tags for articles. In order to do that, you create a `Tag` model and a `TagRepository`. Your repository's constructor should look like that:

```php
<?php
/**
 * Create a new repository instance.
 *
 * @param App\Tag $model 
 * @return void
 */
public function __construct(Tag $model)
{
    $this->model = $model;
}

```

*Note: don't forget the `use` clause for your `Model`.*

```php
<?php
use App\Tag;
```

## How to implement the save() method ##

The `save()` method is meant to enable for implementing a Model-specific saving. Therefore, this method will fill the Model's fields and save it.

**Example:**

Let's take our `Tag` example again. A tag will have a name and a description. Your `save()` should then look like this: 

```php
<?php
/**
 * Resource relative behavior for saving a record.
 * 
 * @param Model $model
 * @param array $inputs
 * @return int id, the id of the saved resource
 */
protected function save(Model $model, Array $inputs)
{
	//Fill the model
	$model->name = $inputs['name'];
    $model->description = $inputs['description'];

    $model->save(); //Save the model
	return $model->id;
}

```

*Note: because of how are handled checkboxes in POST requests (they are not set if unchecked), you need to handle them differently. Simply check if they are set or not.  

```php
<?php
$model->someBoolean = isset($inputs['someBoolean']);
```

### Soft deletion ###

For some resources, you need to keep them stored in the database on deletion instead of completely removing them. To enable this behavior, override `$softDeleted` in your repository. The queries will change accordingly: no soft deleted resource will appear in select queries for example. (A `WHERE is_deleted = 0` is added in every query).

*Note: the resources using this behavior must have a boolean `is_deleted` column and this field must be fillable.*

**Example:**

```php
<?php
protected $softDeleted = true;
```

## ResourceRepository methods ##

| Method                 | Parameters                 | Description                                     |
| ---------------------- | -------------------------- | ----------------------------------------------- |
| `getModel()`           | None                       | Get the model this repository is using          |
| `getAll()`             | None                       | Returns all the existing recordings in an array |
| `getAllOrdered()`      | $orderColumn, $order       | Returns all the existing recordings ordered according to the given column in the given order (ex.: 'asc' or 'desc') |
| `getWhere()`           | $column,$value,$limit=100  | Returns the recordings matching the given WHERE clause | 
| `getById()`            | $id                       | Returns a single recording by its id |
| `getPaginate()`        | $n the amount of recordings per page | Returns a paginate object of the recordings |
| `getPaginateSelect()`  | $n the amount of recordings per page,array $columns the columns to select with optional alias | Returns a paginate object of the recordings with only the selected columns |
| `getPaginateOrdered()` | $n the amount of recordings per page, $orderColumn,$order | Returns a paginate object of the recordings ordered according to the given column and the given order (ex.: 'asc' or 'desc') |
| `exists()`             | $id                        | Get if a record exists with the given id          |