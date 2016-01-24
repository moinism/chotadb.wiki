
Returned when constructor is called. Has following properties and methods:

### Properties

* `ANY`
* `SORT`

Also, every collection becomes its property. For example:

```javascript
DB.create('Test')
```

Would make a property named `Test` that would be a pointer to its `Collection`.

#### `ANY`

Type | Value | Syntax
--- | --- | ---
*Infinity* | Infinity | `DB.ANY`


#### `SORT`

Type | Value | Syntax
--- | --- | ---
*Object* | `{ASC: 1, DSC: -1}` | `DB.SORT.ASC`




### Methods

* [`create`](#create)
* [`select`](#select)
* [`drop`](#drop)
* [`each`](#each)
* [`hasCollection`](#hascollection)
* [`on`](#on)
* [`match`](#match)
* [`repair`](#repair)


#### `create`

To create a new collection.

**Syntax**:
```javascript
var Emails = DB.create('Emails');
```

**Parameters**:

Name | Type | Required
--- | --- | ---
collectionName | *String* | Yes

**Return Type**: `Collection`

**Events Triggered**: `created`


#### `select`

To select a collection.

**Syntax**:
```javascript
var Emails = DB.select('Emails');
```

**Parameters**:

Name | Type | Required
--- | --- | ---
collectionName | *String* | Yes

**Return Type**: `Collection`

**Events Triggered**: None


#### `drop`

To drop a collection.

**Syntax**:
```javascript
DB.drop('Test');
```

**Parameters**:

Name | Type | Required
--- | --- | ---
collectionName | *String* | Yes

**Return Type**: `ChotaDB`

**Events Triggered**: `dropped`


#### `each`

To iterate over every collection in db. This method accepts a callback which is called for each collection.
`this` inside the callback would point to `Collection`. Name of collection is passed to callback as the only parameter.

**Syntax**:
```javascript
DB.each(function (colName) {
  console.log(colName, 'has', this.count(), 'records.');
});
```

**Parameters**:

Name | Type | Required
--- | --- | ---
callback | *Function* | Yes

**Return Type**: `ChotaDB`

**Events Triggered**: None


#### `hasCollection`

To check if one collection exists.

**Syntax**:
```javascript
DB.hasCollection('Emails');
```

**Parameters**:

Name | Type | Required
--- | --- | ---
collectionName | *String* | Yes

**Return Type**: `Boolean`

**Events Triggered**: None



#### `on`

To subscribe to events triggered by ChotaDB.

**Syntax**:
```javascript
DB.on('created', function (result) {
  console.log(result.collection, 'has been created');
});
```

**Parameters**:

Name | Type | Required
--- | --- | ---
event | *String* | Yes
callback | *Function* | Yes

**Return Type**: `ChotaDB`

**Events Triggered**: None


#### `match`

To create regular expressions. This method is a reference to <a href='https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp' target='BLANK'>JavaScript's RegExp</a>

**Syntax**:
```javascript
DB.Emails.find({
  body: DB.match('((?:http|https)(?::\\/{2}[\\w]+)(?:[\\/|\\.]?)(?:[^\\s"]*))')
})
.each(function () {
  console.log('This email contains one ore more URLs.');  
});
```

**Parameters**:

Name | Type | Required
--- | --- | ---
pattern | *String* | Yes
flags | *String* | No

**Return Type**: RegExp pattern of type `Object`

**Events Triggered**: None



#### `repair`

This is a utility method to remove any garbage data that may have been created. May not be needed in usual work.

**Syntax**:
```javascript
DB.repair();
```

**Parameters**: None

**Return Type**: `ChotaDB`

**Events Triggered**: None
