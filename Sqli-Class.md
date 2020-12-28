Use the Sqli() class to execute SQL statements.

	use Stilmark\Database\Sqli;
	
	$sqli = new Sqli();

Example

	$users = $sqli->list('SELECT * FROM users');

Use [[Request|Sqli Class Request Methods]] and [[Query|Sqli Class Query Methods]] methods to execute and return results.

## Methods ##

- [[Sqli Class Request Methods]]
- [[Sqli Class Query Methods]]
