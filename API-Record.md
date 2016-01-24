
Available as `this` inside `each` callback on `collection`.

### Properties

* `data`
* `keys`


#### `data`
Contains raw object of respective `Record`

Example Syntax:
```javascript
DB.Emails.each(function () {
  console.log(this.data);
});
```

Type | Value
--- | ---
*Object* | Object of record


#### `keys`

Contains all the keys found in `Record`

Example Syntax:
To get all the records in `Emails` Collection and sort them in ascending order by `name` key.
```javascript
DB.Emails.each(function () {
  console.log(this.keys);
});
```

Type | Value
--- | ---
*Array* | Array of keys



### Methods

* [`update`](#update)
* [`increment`](#increment)
* [`decrement`](#decrement)
* [`remove`](#remove)


#### `update`

To update a `Record`.

Example Syntax:
```javascript
DB.Emails.each(function () {
  if(this.data.from == 'me@moin.im')
    this.update({
      favorite: true
    });
});
```

Parameters:

Name | Type | Required
--- | --- | ---
update | *Object* | Yes

Return Type: `Record`

Events Triggered: `updated`


#### `increment`

To increment any number by 1.

Example Syntax:
```javascript
DB.Emails.each(function () {
  this.increment('notReadForDays');
});
```

Parameters:

Name | Type | Required
--- | --- | ---
key | *String* | Yes

Return Type: `Record`

Events Triggered: `updated`


#### `increment`

To increment any number by 1.

Example Syntax:
```javascript
DB.Emails.each(function () {
  this.increment('notReadForDays');
});
```

Parameters:

Name | Type | Required
--- | --- | ---
key | *String* | Yes

Return Type: `Record`

Events Triggered: `updated`



#### `decrement`

To decrement any number by 1.

Example Syntax:
```javascript
DB.Emails.each(function () {
  this.decrement('labels');
});
```

Parameters:

Name | Type | Required
--- | --- | ---
key | *String* | Yes

Return Type: `Record`

Events Triggered: `updated`


#### `remove`

To remove a `Record`.

Example Syntax:
```javascript
DB.Emails.each(function () {
  if(this.data.from == 'me@moin.im' && this.data.isRead)
    this.remove();
});
```

Parameters: None

Return Type: `Record`

Events Triggered: `remove`
