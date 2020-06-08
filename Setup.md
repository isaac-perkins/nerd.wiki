# Setup

## Requirements

* Apache (with `mod_rewrite` + `mod_ssl`)
* [Apache OpenNLP](https://opennlp.apache.org/)
* [Apache Solr](http://lucene.apache.org/solr/) {optional}
* Oracle Java 8
* PHP `7.4+`: php-curl php-xml php-mbstring php-pgsql php-tidy php-intl
* PostgreSQL
* Git
* [Composer](https://getcomposer.org/)

## Setup
Clone or download the repository.
```bash
$ git clone https://github.com/isaac-perkins/nerd.git
$ composer update
$ composer setup
```


## Manual Setup
```bash
$ git clone [Path/Nerd]
$ chown -R {you}:www-data ../{dir}
$ chmod -R 755 ../{dir}
$ chmod -R 775 cache
$ chmod -R 775 data
$ chmod -R +x console/bin/*
$ chmod -R 775 http/Resources/views/Emails
$ composer update
$ cd console
$ composer update
$ cd ../bootstrap
$ cp parameters.yml.dist parameters.yml
$ cp settings.php.dist settings.php
$ nano parameters.yml
$ nana settings.php
$ cd ..
$ console/nerd install
$ cd ../public
$ gulp build
```

#### Allow users to edit configuration
```bash
$ chmod 775 bootstrap/settings.php
```

#### Allow users to edit wiki
```bash
$ chmod 775 -R wiki
```


## Apache Solr

Basic Solr setup, suitable for dev and testing. See [Solr documentation](https://lucene.apache.org/solr/resources.html) for further details.

### Install
- Download latest [Apache Solr](http://lucene.apache.org/solr/) and extract.
- From that extracted directory
- Start Solr:

```bash
$ bin/solr start  
```

### Create core

- Copy solr conf files:

```bash
$ cp -r server/solr/configsets/_default/conf/* server/solr/[Your-Core-Name]/conf
```

- Access Solr core admin page: (http://127.0.0.1:8983/solr/#/~cores) and add [Your-Core-Name].


### Remove documents

http://localhost:8983/solr/#/foresight/documents

Change document type to XML, paste the following to delete all...
```bash
  <delete><query>*:*</query></delete
```
