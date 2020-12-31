Use the Dba() class to build database queries programatically.

	use Stilmark\Database\Dba;
	
	$db = new Dba();

Example

	$users = $db->table('users')->where(['id : >' => 1])->list();

Use [Set](https://github.com/Stilmark/Database/wiki/Dba-Class-Set-Methods) and [Request](https://github.com/Stilmark/Database/wiki/Dba-Class-Request-Methods) methods to build queries and return results.

## Methods ##

- [[Dba Class Set Methods]]
- [[Dba Class Request Methods]]
- [[Dba Class Put Methods]]
