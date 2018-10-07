Getting the BoilerMake API up and running takes less than five minutes. Here's what you need:

### Server Requirements
* PHP >= 7.1.3
  * OpenSSL PHP Extension
  * PDO PHP Extension
  * Mbstring PHP Extension
  * Tokenizer PHP Extension
  * XML PHP Extension
  * Ctype PHP Extension
  * JSON PHP Extension
* [Nginx](https://www.nginx.com)
* [Composer](https://getcomposer.org)
* MySQL or PostgreSQL


### Installation
* Clone the repository
* Run `composer install`
* Copy `.env.example` to `.env` and configure your database credentials
* Run `php artisan migrate`
* Run `php artisan db:seed`
* Generate a JWT secret: `php artisan jwt:secret`
* Generate an application key: `php artisan key:generate`

* If you're using Apache, read this: https://github.com/tymondesigns/jwt-auth/wiki/Authentication