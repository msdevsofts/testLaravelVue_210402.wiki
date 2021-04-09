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

# Troubleshooting
## Build Error
### Lifecycle Error
~~~
13 verbose stack Error: @ dev: `npm run development`
13 verbose stack Exit status 1
13 verbose stack     at EventEmitter.<anonymous> (/usr/lib/node_modules/npm/node_modules/npm-lifecycle/index.js:332:16)
13 verbose stack     at EventEmitter.emit (events.js:314:20)
13 verbose stack     at ChildProcess.<anonymous> (/usr/lib/node_modules/npm/node_modules/npm-lifecycle/lib/spawn.js:55:14)
13 verbose stack     at ChildProcess.emit (events.js:314:20)
13 verbose stack     at maybeClose (internal/child_process.js:1022:16)
13 verbose stack     at Process.ChildProcess._handle.onexit (internal/child_process.js:287:5)
~~~

If you got the above error, you can fix it by the following steps:

1. Restart Docker Desktop
1. Run `docker-compose up -d`
1. Run `npm run dev` again
