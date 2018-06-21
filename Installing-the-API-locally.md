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
5. Message me [on Slack](https://slack.getdirectus.com) (@Rijk) to get the/a demo schema  
  (I know, not the easiest way, but seeing the schema changes pretty often during active development, this is the best way to make sure you have an up-to-date schema 😊
6. Build the core extensions for production by going into the `extensions` folder and running `npm install && npm run build`

