Following events are available in ChotaDB.

* [`error`](#error)
* [`created`](#created)
* [`dropped`](#dropped)
* [`inserted`](#inserted)
* [`updated`](#updated)
* [`removed`](#removed)

You can use the `on` method on `ChotaDB` instance to subscribe to any event.

e.g.:
```javascript
  var DB = ChotaDB();

  DB.on('error', function(err) {
    console.error(err);
  }).on('created', function(res) {
    console.log(res);
  }).on('inserted', function(res) {
    console.log(res);
  }).on('updated', function(res) {
    console.log(res);
  }).on('removed', function(res) {
    console.log(res);
  }).on('dropped', function(res) {
    console.log(res);
  });
```

Callback to every event is passed an object related to that event.

### `error`
Fires when any error occurs. An object related to that event is passed to callback.
Callback object:

```javascript
{
  code: errorCode,
  reason: errorReason
}
```

`code` would be an integer from [error codes](#error-codes). `reason` would be a human-friendly string explanation of error.

### `created`
Fired when any collection is created.
Object passed to callback would contain the name of newly created collection.

Callback object:

```javascript
{
  collection: name
}
```

### `dropped`
Fired when any collection is dropped/deleted.
Object passed to callback would contain the name of dropped collection.

Callback object:

```javascript
{
  collection: name
}
```

### `inserted`
Fired when a new record is inserted to any collection.
Callback object:

```javascript
{
  collection: collectionName,
  data: dataInsrted
}
```

### `updated`
Fired when a record is changed in any collection.
Callback object:

```javascript
{
  collection: collectionName,
  change: newData,
  affected: affected
}
```

In this callback object, `change` is an object that contain only the newly added data in key/value format.
`affected` is an array that contains `_id`s of the all records this change was applied to.

### `removed`
Fired when a record is removed in any collection.
Callback object e.g.:

```javascript
{
  collection: collectionName,
  removed: removed
}
```

`removed` in callback object is an array that contains `_id`s of the all records that have been removed and are no longer available.

#### Error codes

* 1: When [`create`](https://github.com/moinism/chotadb/wiki/API-ChotaDB#create) is called but the name passed to it is not allowed or a collection with that name already exists.
A collection cannot be created with the name that is either a `property` or a `method` of [`ChotaDB`](https://github.com/moinism/chotadb/wiki/API-ChotaDB) instance.
* 2: When [`select`](https://github.com/moinism/chotadb/wiki/API-ChotaDB#select) is called and passed a name of collection that does not exists.
* 3: When ChotaDB is not able to store data. Probably due to reaching browser's storage quota limits.


#### Multiple Triggers
`inserted`, `updated` and `removed` can be fired multiple times.

`inserted` would be fired multiple times if `bulkInsert` is used.

`update` would be fired multiple times if `update` is called on record individually. i.e: Used in `each`.

`removed` would be fired multiple times if `remove` is called on record individually. i.e: Used in `each`.
