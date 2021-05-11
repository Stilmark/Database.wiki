You can return rows from the database by building queries programatically and format the output using these methods.

### row( [int $id] ) ###

Return a single row. Optionally include row id `similar to the method rowId()`.

	$user = $db->table('users')->row();
	
Result:

```json
{
  "id": "1",
  "firstName": "Hans",
  "lastName": "Gruber",
  "email": "hans@gruber.com"
}
```

### rowId( int $id ) ###

Return a single row using ID.

	$user = $db->table('users')->rowId(2);
	
Result:

```json
{
  "id": "2",
  "firstName": "Lars",
  "lastName": "Ulrich",
  "email": "lars@metal.com"
}
```

### list( [$key] ) ###

Return multiple rows.

	$users = $db->table('users')->where(['id : >' => 1])->list();
	
Result:

```json
[
  {
    "id": "2",
    "firstName": "Lars",
    "lastName": "Ulrich",
    "email": "lars@metal.com"
  },
  {
    "id": "3",
    "firstName": "Hans",
    "lastName": "Nickerdorph",
    "email": "hans@nick.com"
  }
]
```

Use optional column name (key) to return multiple rows into array indexed by column value.

	$users = $db->table('users')->where(['created : IS NOT' => null])->listId('created');

Result:

```json
{
  "2020-12-24": {
    "id": "2",
    "firstName": "Lars",
    "lastName": "Ulrich",
    "email": "lars@metal.com",
    "created": "2020-12-24"
  },
  "2020-12-28": {
    "id": "3",
    "firstName": "Hans",
    "lastName": "Nickerdorph",
    "email": "hans@nicksport.com",
    "created": "2020-12-28"
  }
}
```

### listId( [$key = 'id'] ) ###

_Alias of list()_. Default key is `id`.

### groupId( [$key = 'id'] ) ###

Return multiple rows into array grouped by column values. Default key is `id`. 

	$users = $db->table('users')->groupId('category');
	
Result:

```json
{
  "client": [
    {
      "id": "1",
      "firstName": "Hans",
      "lastName": "Gruber",
      "email": "hans@gruber.com",
      "category": "client",
      "created": null
    },
    {
      "id": "3",
      "firstName": "Hans",
      "lastName": "Nickerdorph",
      "email": "hans@nicksport.com",
      "category": "client",
      "created": "2020-12-28"
    }
  ],
  "partner": [
    {
      "id": "2",
      "firstName": "Lars",
      "lastName": "Ulrich",
      "email": "lars@metal.com",
      "category": "partner",
      "created": "2020-12-24"
    }
  ]
}
```