# Dba() #

Use the Dba() class to build database queries programatically.

	use Stilmark\Database\Dba;
	
	$db = new Dba();

## Dba Set Methods ##

### table( *string* ) ###

Set the name of the table to query.

	$db->table('users');

### columns( *string* | *array* ) ###

Select which columns to return. Can be a single column or an array of columns.

	$db->columns('email');
	
	$db->columns(['id', 'email']);

### where( *array* ) ###

Filter the query using an array of keys and values. For example `WHERE id = 1` 

	$db->where(['id' => 1]);

or `WHERE id IN (1,2)`

	$db->where(['id' => [1,2]]);

or Mysql functions like CURDATE(), DATE_SUB() `WHERE created = CURDATE()`

	$db->where(['created' => 'CURDATE()']);
	
or using operators in combination with the column key (seperated by colon) `WHERE id >= 1` or `WHERE email LIKE '%.com'`

	$db->where(['id : >=' => 1]);
	
	$db->where(['email : like' => '%.com']);

Supported operators `=, <, >, <=, >=, LIKE`

### orderBy( *string* | *array* ) ###

Sort the results by one or more columns including sort order `ORDER BY created DESC`.

	$db->orderBy('created DESC');
	
	$db->orderBy(['firstName', 'created DESC'])

### groupBy( *string* | *array* ) ###

Group rows by columns. `SELECT category, count(id) count FROM users GROUP BY category`

	$users = $db->table('users')->columns(['category', 'count(id) count'])->groupBy('category')->list();

```json
[
  {
    "category": "client",
    "count": "2"
  },
  {
    "category": "partner",
    "count": "1"
  }
]
```