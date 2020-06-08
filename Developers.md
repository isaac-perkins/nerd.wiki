# Developers

## PHP

### Overview
The Nerd Dashboard is PHP 7 using:
- [Slim Framework](http://www.slimframework.com/)
- [Twig templates](https://twig.symfony.com/)
- [Laravel Eloquent](https://laravel.com/docs/5.8/eloquent)
- [Cartalyst Sentinel](https://cartalyst.com/manual/sentinel/2.0)

### PHPUnit Tests
```bash
$ cd http/Test
$ phpunit . --bootstrap ../../vendor/autoload.php
```

#### Run individual Tests
```bash
$ comnposer test
$ composer/vendor/phpunit tests/TestCase/Domain/Jobs/AddJobTest.php
```

#### Format Code
```bash
php-cs-fixer fix http
```


## Javascript
Download dependencies:
```bash
$ npm update
```

### Gulp
The Gulp script builds project js files from /assets/js directory to public/assets/js/.min.js and
moves dependencies from node_modules directory to public/assets/js/vendor/ where they're just
included as needed by the twig templates
```bash
$ gulp
```


## PostgreSQL
``` sql
psql {databasename} < database/seed/create.sql
```


### Sass
Build css files:
```bash
$ sass --watch ./assets/scss/training.scss ./public/assets/css/training.min.css --style compressed
$ sass --watch ./assets/scss/nerd.scss ./public/assets/css/nerd.min.css --style compressed
```


## Java
Import project from console/src/nerd
