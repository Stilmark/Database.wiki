You can create or update rows in the database by building queries programatically.

### create() ###

Request a single row.

	$user = $db->table('users')->values(['firstName' => 'Trevor', 'lastName' => 'Smith'])->create();
	
Result:

```json
{

}
```

### replace() ###

### update() ###

### updateById() ###

### delete() ###
