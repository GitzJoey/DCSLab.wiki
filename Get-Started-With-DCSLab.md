# Requirement (Windows)
  * Download & Install Git, Tortoise Git
  * Download & Extract PHP to C:/php (default)
  * Copy php.ini-development and rename to php.ini
  * Edit php.ini enable these extension
    ```
    extension=bz2
    extension=curl
    extension=ffi
    extension=ftp
    extension=fileinfo
    extension=gd
    extension=gettext
    extension=gmp
    extension=intl
    extension=imap
    extension=ldap
    extension=mbstring
    extension=exif      ; Must be after mbstring as it depends on it
    extension=mysqli
    ;extension=oci8_12c  ; Use with Oracle Database 12c Instant Client
    ;extension=oci8_19  ; Use with Oracle Database 19 Instant Client
    extension=odbc
    extension=openssl
    ;extension=pdo_firebird
    extension=pdo_mysql
    ;extension=pdo_oci
    extension=pdo_odbc
    extension=pdo_pgsql
    extension=pdo_sqlite
    extension=pgsql
    extension=shmop
    ```
  * Download & Install Composer, NPM / NodeJS
  * Download & Install VS Code

# Installation

  * Pull DCSLab to your local machine
  * run command (api directory):  
    ```
    composer install
    ```
  * run command (web directory):  
    ```
    npm install     
    ```
  * copy .env.example .env (api + web directory)
  * Fill connection string, redis, pusher in .env (api)
  * Fill pusher in .env (web)
  * run command (api directory) :  
    ```
    php artisan migrate:fresh --seed
    php artisan app:user create
    php artisan app:seed
    php artisan key:generate
    ```
  * Fill your default login credentical
  * Play serve (api directory)
  * Play dev (web directory)
  * Open [http://localhost:5173](http://localhost:5173) on your browser and login with your credentical u have created (we recommend use Firefox for better experience)

# How do we get started
```
Creating Database Business :
01.01. Create file migration
01.02. Create model

Creating Seeder :
02.01. Create factory
02.02. Create table seeder
02.03. Insert seeder into AppHelper ##
02.04. Test the seeder make sure it works

Creating Actions :
03.01. Create actions
03.02. Register service in AppServiceProvider ##
03.03. Create actions test
03.04. Test CRUD make sure it works

Creating Controller :
04.01. Make Rule ex. IsValid Rule
04.02. Update validation_attributes
04.03. Make Resource
04.04. Make Request
04.01. Update Rules.php
04.05. Update laratrust_seeder *
04.06. Make Policy
04.07. Make Controller
04.08. Insert to API.php (delete ziggy.js after insert something)
04.09. Create API Test, the content is adjusted (estimates the probability that may occur)
04.10. Test that make sure it works

Creating Front End :
05.01. Insert translate which we want to add in id.json
05.02. Insert translate which we want to add in en.json
05.03. Create Type
05.04. Create Service
05.05. Update dashboard service impl
05.06. Create vue file
05.07. Update Index.js
05.08. Update Router
```
