# Backend Workflow
Here is our backend workflow...
![Konsep MVC + Filenya](https://user-images.githubusercontent.com/80502098/158575616-314737ab-4299-4614-9eb3-3d86e32c1245.png)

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
  * Fill connection pusher in .env
  * Open terminal on your VSCode and run this line per line :  
    ```
    composer install
    php artisan app:install
    php artisan serve
    ```
  * Fill your default login credentical
  * Open [http://localhost:8000/login](http://localhost:8000/login) on your browser and login with your credentical u have created (we recommend use Firefox for better experience)
