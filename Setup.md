# Setup

## Requirements

* Oracle Java 8+
* PHP `7.4+`: php-curl php-xml php-mbstring php-pgsql php-tidy php-intl
* PostgreSQL
* Git
* [Composer](https://getcomposer.org/)
#### Optional
* [Apache httpd](https://httpd.apache.org/) with `mod_rewrite` + `mod_ssl`
* [Apache Solr](http://lucene.apache.org/solr/) 
* [Apache Tika](https://tika.apache.org/)

## Setup
Clone or download the repository and run setup.
```bash
$ git clone https://github.com/isaac-perkins/nerd.git
$ composer setup
```


## Manual Setup
```bash
$ git clone [Path/Nerd]
$ chown -R {you}:www-data ../{dir}
$ chmod -R 755 ../{dir}
$ chmod -R 775 cache
$ chmod -R 775 data
$ chmod +x console/bin/*
$ chmod -R 775 templates/emails
$ composer update
$ cd console
$ composer update
$ cp .env.dist .env
$ nano .env
$ nano config/config.xml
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
$ cp -r server/solr/configsets/_default/conf/* server/solr/{your-core-name}/conf
```

- Access Solr core admin page: (http://127.0.0.1:8983/solr/#/~cores) and add {your-core-name}.


### Remove documents

http://localhost:8983/solr/#/{your-core-name}/documents

Change document type to XML, paste the following to delete all...
```bash
  <delete><query>*:*</query></delete
```
