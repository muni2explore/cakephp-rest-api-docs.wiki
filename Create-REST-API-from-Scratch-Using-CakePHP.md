## Step 1: Install CakePHP using Composer
```bash
composer create-project --prefer-dist cakephp/app PROJECT_NAME
```
## Step:2 Rename .env.default to .env file in config directory

Now go to config directory and .env.default to .env file. Now keep all your configuration related stuff here.

```php
export DB_HOST="localhost"
export DB_NAME="autocomplete"
export DB_USERNAME="root"
export DB_PASSWORD="mysql"
```

## Load .env file to your application 

Now go to config directory and open bootstrap.php file, and uncomment the following lines of scripts

```php
if (!env('APP_NAME') && file_exists(CONFIG . '.env')) {
    $dotenv = new \josegonzalez\Dotenv\Loader([CONFIG . '.env']);
    $dotenv->parse()
        ->putenv()
        ->toEnv()
        ->toServer();
}
```
