You can request rows from the database by building queries programatically and format the output using these methods.

### row() ###

Request a single row.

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

### rowId( _int_ ) ###

Request a single row.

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

### list() ###

Request multiple rows.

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

### listId( [$key = 'id'] ) ###

### groupId( [$key = 'id'] ) ###