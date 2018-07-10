* [Installing the app locally](https://github.com/directus/app/wiki/Installing-the-app-locally)

## Requirements

* PHP 5.6+
* MySQL 5.6+
* A webserver (comes with `.htaccess` for Apache included)

## Steps

1. Clone [the repo](http://github.com/directus/api)
2. Install the composer dependencies  
  `composer install`
3. Rename `/config/api_example.php` to `/config/api.php`
4. Enter the right MySQL information in `/config/api.php`
5. [Download a demo database setup](https://sql.directus.app/demo.sql) so you have something to work with
6. Build the core extensions for production by going into the `extensions` folder and running `npm install && npm run build`

