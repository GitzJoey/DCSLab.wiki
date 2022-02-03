# Backend Workflow
Here is our backend workflow...

![DCSLab Workflow](https://serving.photos.photobox.com/41651305c562a5fb6e3ef2a6b7b9e770fbd80bcff8db7baa3cf8368b4e21cbaae05d0236.jpg)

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
  * copy .env.example .env
  * Fill connection string in .env
  * Fill connection redis in .env
  * Open terminal on your VSCode and run this line per line :  
    ```
    composer install
    php artisan app:install
    php run watch
    php artisan serve
    ```
  * Fill your default login credentical
  * Open [http://localhost:8000/login](http://localhost:8000/login) on your browser and login with your credentical u have created (we recommend use Firefox for better experience)
