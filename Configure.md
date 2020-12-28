Database connection credentials should be passed using `$_ENV` variables: DB_HOST, DB_DATABASE,  DB_USERNAME, DB_PASSWORD. 

These can ideally be stored in the project's `.env` file, which can be loaded using [Dotenv](https://github.com/symfony/dotenv):

	use Symfony\Component\Dotenv\Dotenv;

	$dotenv = new Dotenv();
	$dotenv->load(__DIR__.'/.env');

### ENV configuration file ###

	DB_HOST=127.0.0.1
	DB_DATABASE=test
	DB_USERNAME=test
	DB_PASSWORD=test

## Usage ##

- [[Dba Class]]
- [[Dba Class Set Methods]]
- [[Dba Class Request Methods]]

- [[Sqli Class]]
- [[Sqli Class Request Methods]]
- [[Sqli Class Query Methods]]
