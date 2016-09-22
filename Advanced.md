#### `setContainer()`, `getContainer()`

The `setContainer` method sets the IoC container instance, while `getContainer` returns it:
```php
// Set the IoC container instance
$repository->setContainer(new \Illuminate\Container\Container());

// Get the IoC container instance:
$container = $repository->getContainer();
```

#### `setModel()`, `getModel()`

The `setModel` method sets the repository model, while `getModel` returns it:
```php
// Set the repository model
$repository->setModel(\App\User::class);

// Get the repository model
$repositoryModel = $repository->getModel();
```

#### `setRepositoryId()`, `getRepositoryId()`

The `setRepositoryId` method sets the repository identifier, while `getRepositoryId` returns it (it could be anything you want, but must be **unique per repository**):
```php
// Set the repository identifier
$repository->setRepositoryId('rinvex.repository.uniqueid');

// Get the repository identifier
$repositoryId = $repository->getRepositoryId();
```

#### `setCacheLifetime()`, `getCacheLifetime()`

The `setCacheLifetime` method sets the repository cache lifetime, while `getCacheLifetime` returns it:
```php
// Set the repository cache lifetime
$repository->setCacheLifetime(123);

// Get the repository cache lifetime
$cacheLifetime = $repository->getCacheLifetime();
```

#### `setCacheDriver()`, `getCacheDriver()`

The `setCacheDriver` method sets the repository cache driver, while `getCacheDriver` returns it:
```php
// Set the repository cache driver
$repository->setCacheDriver('redis');

// Get the repository cache driver
$cacheDriver = $repository->getCacheDriver();
```

#### `enableCacheClear()`, `isCacheClearEnabled()`

The `enableCacheClear` method enables repository cache clear, while `isCacheClearEnabled` determines it's state:
```php
// Enable repository cache clear
$repository->enableCacheClear(true);

// Disable repository cache clear
$repository->enableCacheClear(false);

// Determine if repository cache clear is enabled
$cacheClearStatus = $repository->isCacheClearEnabled();
```

#### `createModel()`

The `createModel()` method creates a new repository model instance:
```php
$repositoryModelInstance = $repository->createModel();
```

#### `forgetCache()`

The `forgetCache()` method forgets the repository cache:
```php
$repository->forgetCache();
```

#### `with()`

The `with` method sets the relationships that should be eager loaded:
```php
$repository->with(['relationship']);
```

#### `where()`

The `with` method adds a basic where clause to the query:
```php
$repository->where('slug', '=', 'example');
```

#### `whereIn()`

The `whereIn` method adds a "where in" clause to the query:
```php
$repository->whereIn('id', [1, 2, 5, 8]);
```

#### `whereNotIn()`

The `whereNotIn` method adds a "where not in" clause to the query:
```php
$repository->whereNotIn('id', [1, 2, 5, 8]);
```

#### `whereHas()`

The `whereHas` method adds a "where has relationship" clause to the query:
```php
$repository->whereHas('attachments', function ($query) use ($attachment) {
    $query->where('attachment_id', $attachment);
});
```

> **Note:** All of the `where*` methods are chainable & could be called multiple times in a single request. It will hold all where clauses in an array internally and apply them all before executing the query.

#### `offset()`

The `offset` method sets the "offset" value of the query:
```php
$repository->offset(5);
```

#### `limit()`

The `limit` method sets the "limit" value of the query:
```php
$repository->limit(9);
```

#### `orderBy()`

The `orderBy` method adds an "order by" clause to the query:
```php
$repository->orderBy('id', 'asc');
```

#### `groupBy()`

The `orderBy` method adds an "group by" clause to the query:
```php
$repository->groupBy(['password'])->groupBy('name');
```

#### `having()`

The `having` method adds a "and having" clause to the query:
```php
$repository->having('column','operator','value');
```

#### `orHaving()`

The `having` method adds a "or having" clause to the query:
```php
$repository->orHaving('column','operator','value');
```

#### `findBy()`

The `findBy` method finds an entity by one of it's attributes:
```php
$entity = $repository->findBy('id', 1);
```

#### `findFirst()`

The `findFirst` method finds first entity:
```php
$firstEntity = $repository->findFirst();
```

#### `findAll()`

The `findAll` method finds all entities:
```php
$allEntities = $repository->findAll();
```

#### `paginate()`

The `paginate` method paginates all entities:
```php
$entitiesPagination = $repository->paginate(15, ['*'], 'page', 2);
```
As you can guess, this query the first 15 records, in the second page.

#### `simplePaginate()`

The `simplePaginate` method paginates all entities into a simple paginator:
```php
$entitiesSimplePagination = $repository->simplePaginate(15);
```

#### `findWhere()`

The `findWhere` method finds all entities matching where conditions:
```php
// Matching values with equal '=' operator
$repository->findWhere(['slug', '=', 'example']);
```

#### `findWhereIn()`

The `findWhereIn` method finds all entities matching whereIn conditions:
```php
$includedEntities = $repository->findwhereIn(['id', [1, 2, 5, 8]]);
```

#### `findWhereNotIn()`

The `findWhereNotIn` method finds all entities matching whereNotIn conditions:
```php
$excludedEntities = $repository->findWhereNotIn(['id', [1, 2, 5, 8]]);
```

#### `findWhereHas()`

The `findWhereHas` method finds all entities matching whereHas conditions:
```php
$entities = $repository->findWhereHas([
    'attachments', 
    function ($query) use ($attachment) {
        $query->where('attachment_id', $attachment);
    }
]);
```

> **Notes:**
> - The `findWhereHas` method will return a collection of entities that match the condition inside the closure. If you need to embed the `attachments` relation, in this case, you'll need to call `with()` method before calling `findWhereHas()` like this: `$repository->with('attachments')->findWhereHas([...]);`
> - Signature of all of the `findWhere`, `findWhereIn`, and `findWhereNotIn` methods has been changed since **v2.0.0**.
> - All of the `findWhere`, `findWhereIn`, and `findWhereNotIn` methods utilize the `where`, `whereIn`, and `whereNotIn` methods respectively, and thus takes first argument as an array of same parameters required by the later ones.
> - All of the `find*` methods are could be filtered with preceding `where` clauses, which is chainable by the way. All `where` clauses been hold in an array internally and applied before executing the query. Check the following examples:

Example of filtered `findAll` method:
```php
$allFilteredEntities = $repository->where('slug', '=', 'example')->findAll();
```

Another example of filtered `findFirst` method with chained clauses:
```php
$allFilteredEntities = $repository->where('name', 'LIKE', '%TEST%')->where('slug', '=', 'example')->findFirst();
```

#### `create()`

The `create` method creates a new entity with the given attributes:
```php
$createdEntity = $repository->create(['name' => 'Example']);

// Assign created entity status and instance variables
list($status, $instance) = $createdEntity;
```

#### `update()`

The `update` method updates an entity with the given attributes:
```php
$updatedEntity = $repository->update(1, ['name' => 'Example2']);

// Assign updated entity status and instance variables
list($status, $instance) = $updatedEntity;
```

#### `delete()`

The `delete` method deletes an entity with the given id:
```php
$deletedEntity = $repository->delete(1);

// Assign deleted entity status and instance variables
list($status, $instance) = $deletedEntity;
```

#### `beginTransaction()`

Start a new database transaction.
```php
$repository->beginTransaction();
```

#### `commit()`

Commit the active database transaction.
```php
$repository->commit();
```

#### `rollBack()`

Rollback the active database transaction.
```php
$repository->rollBack();
```

#### `count()`

Retrieve the "count" result of the query.
```php
$repository->count($columns = '*');
```

#### `min()`

Retrieve the minimum value of a given column.
```php
$repository->min($column);
```

#### `max()`

Retrieve the maximum value of a given column.
```php
$repository->max($column);
```

#### `avg()`

Retrieve the average value of a given column.
```php
$repository->avg($column);
```
    
#### `sum()`

Retrieve the sum of the values of a given column.
```php
$repository->sum($column);
```

> **Notes:**
> - All `find*` methods take one more optional parameter for selected attributes.
> - All `set*` methods returns an instance of the current repository, and thus can be chained.
> - `create`, `update`, and `delete` methods always return an array with two values, the first is action status whether it's success or fail as a boolean value, and the other is an instance of the model just operated upon.
> - It's recommended to set IoC container instance, repository model, and repository identifier explicitly through your repository constructor like the above example, but this package is smart enough to guess any missing requirements. [Check Automatic Guessing Section](#automatic-guessing)
