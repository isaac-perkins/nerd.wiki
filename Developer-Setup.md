
### Sass

Build two main css files using the commands below

```bat

$ sass --watch ./assets/scss/training.scss ./public/assets/css/training.min.css --style compressed

$ sass --watch ./assets/scss/nerd.scss ./public/assets/css/nerd.min.css --style compressed
```

# Javascript & Gulp

Download dependencies
```bat
$ npm updated
```

## Gulp
The Gulp script builds project js files from /assets/js directory to public/assets/js/.min.js and
moves dependencies from node_modules directory to public/assets/js/vendor/ where they're just
included as needed by the twig templates

```bat
$ gulp
```


## PHP

#### Overview

The Nerd Dashboard is PHP 7 using the [Slim Framework](http://www.slimframework.com/) with [Twig templates](https://twig.symfony.com/). Database operations using [Laravel Eloquent](https://laravel.com/docs/5.8/eloquent). Authentication with [Cartalyst Sentinel](https://cartalyst.com/manual/sentinel/2.0)


#### PHPUnit Tests

Unit testing coverage is unfortunately pretty low at this point, models(http/Model/) files though, do have some coverage.    

#### Run all

```bat
$ cd http/Test
$ phpunit . --bootstrap ../../vendor/autoload.php
```


#### Run individual Tests
```bat
$ phpunit http/Test/TrainingTest.php --bootstrap vendor/autoload.php
```


#### Format Code
```bat
php-cs-fixer fix http
```

## Java

Import project into IDE: nerd/console/jar-src

