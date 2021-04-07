# How to Install
## Laravel

In the application container, input following command:
~~~sh
cd /var/www/html
laravel create-project laravel/laravel .
~~~

If the .env file is not exists, make a copy the sample (.env.sample) as .env.
Then generate an application key and clear cache with following command:
~~~sh
php artisan key:generate && php artisan cache:clear
~~~

Building the node.js packages, you can access the welcome page.
~~~sh
npm install && npm run dev
npm audit fix
~~~

## Vue.js

Using Vue.js with Laravel, you must install "laravel/ui" with composer command.
~~~sh
composer require laravel/ui --dev
~~~

Generate UI scaffold:
~~~sh
php artisan ui vue
~~~

Authentication UI scaffold:
~~~sh
php artisan ui vue --auth
~~~

Finally, build to use:
~~~sh
npm install && npm run dev
~~~
