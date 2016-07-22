
- [Usage](#usage)
    - [Quick Example](#quick-example)
    - [Detailed Documentation](#detailed-documentation)
        - [`setContainer()`, `getContainer()`](#setcontainer-getcontainer)
        - [`setModel()`, `getModel()`](#setmodel-getmodel)
        - [`setRepositoryId()`, `getRepositoryId()`](#setrepositoryid-getrepositoryid)
        - [`setCacheLifetime()`, `getCacheLifetime()`](#setcachelifetime-getcachelifetime)
        - [`setCacheDriver()`, `getCacheDriver()`](#setcachedriver-getcachedriver)
        - [`enableCacheClear()`, `isCacheClearEnabled()`](#enablecacheclear-iscacheclearenabled)
        - [`createModel()`](#createmodel)
        - [`forgetCache()`](#forgetcache)
        - [`with()`](#with)
        - [`where()`](#where)
        - [`whereIn()`](#wherein)
        - [`whereNotIn()`](#wherenotin)
        - [`offset()`](#offset)
        - [`limit()`](#limit)
        - [`orderBy()`](#orderby)
        - [`find()`](#find)
        - [`findBy()`](#findby)
        - [`findAll()`](#findall)
        - [`paginate()`](#paginate)
        - [`simplePaginate()`](#simplepaginate)
        - [`findWhere()`](#findwhere)
        - [`findWhereIn()`](#findwherein)
        - [`findWhereNotIn()`](#findwherenotin)
        - [`create()`](#create)
        - [`update()`](#update)
        - [`delete()`](#delete)
    - [Code To An Interface](#code-to-an-interface)
    - [Add Custom Implementation](#add-custom-implementation)
    - [EloquentRepository Fired Events](#eloquentrepository-fired-events)
    - [Mandatory Repository Conventions](#mandatory-repository-conventions)
    - [Automatic Guessing](#automatic-guessing)
    - [Flexible & Granular Caching](#flexible--granular-caching)
        - [Whole Application Cache](#whole-application-cache)
        - [Individual Query Cache](#individual-query-cache)
        - [Temporary Skip Individual HTTP Request Cache](#temporary-skip-individual-http-request-cache)


> A good programmer is someone who always looks both ways before crossing a one-way street. -Doug Linder

_**So, you decided to read more, ha?! Awesome!! :D**_

___


#### `setContainer()`, `getContainer()`

The `setContainer` method sets the IoC container instance, while `getContainer` returns it:
```php
// Set the IoC container instance
$this->setContainer(new \Illuminate\Container\Container());

// Get the IoC container instance:
$container = $this->getContainer();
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
$repository->whereIn('id', [1, 2, 5, 8);
```

#### `whereNotIn()`

The `whereNotIn` method adds a "where not in" clause to the query:
```php
$repository->whereNotIn('id', [1, 2, 5, 8);
```

> **Note:** All of the `where`, `whereIn`, and `whereNotIn` methods are chainable & could be called multiple times in a single request. It will hold all where clauses in an array internally and apply them all before executing the query.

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

#### `find()`

The `find` method finds an entity by it's primary key:
```php
$entity = $repository->find(1);
```

#### `findBy()`

The `findBy` method finds an entity by one of it's attributes:
```php
$entity = $repository->findBy('id', 1);
```

#### `findAll()`

The `findAll` method finds all entities:
```php
$allEntities = $repository->findAll();
```

#### `paginate()`

The `paginate` method paginates all entities:
```php
$entitiesPagination = $repository->paginate(15);
```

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
$includedEntities = $repository->findwhereIn('id', [1, 2, 5, 8);
```

#### `findWhereNotIn()`

The `findWhereNotIn` method finds all entities matching whereNotIn conditions:
```php
$excludedEntities = $repository->findWhereNotIn('id', [1, 2, 5, 8);
```

> **Notes:**
> - Signature of all of the `findWhere`, `findWhereIn`, and `findWhereNotIn` methods has been changed since **v2.0.0**.
> - All of the `findWhere`, `findWhereIn`, and `findWhereNotIn` methods utilize the `where`, `whereIn`, and `whereNotIn` methods respectively, and thus takes first argument as an array of same parameters required by the later ones.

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

> **Notes:**
> - All `find*` methods take one more optional parameter for selected attributes.
> - All `set*` methods returns an instance of the current repository, and thus can be chained.
> - `create`, `update`, and `delete` methods always return an array with two values, the first is action status whether it's success or fail as a boolean value, and the other is an instance of the model just operated upon.
> - It's recommended to set IoC container instance, repository model, and repository identifier explicitly through your repository constructor like the above example, but this package is smart enough to guess any missing requirements. [Check Automatic Guessing Section](#automatic-guessing)
