Use the Dba() class to build database queries programatically.

	use Stilmark\Database\Dba;
	
	$db = new Dba();

Example

	$users = $db->table('users')->where(['id : >' => 1])->list();

Use [Scope](https://github.com/Stilmark/Database/wiki/Dba-Class-Scope-Methods) and [Request](https://github.com/Stilmark/Database/wiki/Dba-Class-Return-Methods) methods to build queries and return results.

## Methods ##

- [[Dba Class Scope Methods]]
- [[Dba Class Return Methods]]
- [[Dba Class Put Methods]]
