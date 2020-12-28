Use the Sqli() class to execute SQL statements.

	use Stilmark\Database\Sqli;
	
	$sqli = new Sqli();

Example

	$users = $sqli->list('SELECT * FROM users');

Use [Request](https://github.com/Stilmark/Database/wiki/Sqli-Class-Request-Methods) methods to execute and return results.