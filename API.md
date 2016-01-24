This section will contain all the details on ChotaDB API.

ChotaDB has following instance types:

* `DB`
* `Collection`
* `Record`

`DB`:

Returned when constructor is called. Has following methods:

* `create`
* `drop`
* `each`
* `hasCollection`
* `on`
* `match`
* `repair`
* `select`

Also, every collection becomes its property. For example:

```javascript
DB.create('Test')
```

Would make a property named `Test` on `DB` instance that would be a pointer to its `Collection`.
