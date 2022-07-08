Steps when major changes (either Laravel or Vue) happen.

# Root (DCSLab) folder
  * Create __README.md__ and update the contents
  * Create __CHANGELOG.md__ and update the contents
  * Clone Laravel
    ```
    composer create-project laravel/laravel api
    ```
  * Create Vue with Vite
    ```
    npm create vite@latest

    √ Project name: ... web
    √ Select a framework: » vue
    √ Select a variant: » vue
    ```

# API (Laravel)
  * Composer install
    ```
    composer require laravel/breeze --dev

    composer require cmgmyr/messenger doctrine/dbal intervention/image league/flysystem-aws-s3-v3 predis/predis pusher/pusher-php-server santigarcor/laratrust spatie/laravel-activitylog tightenco/ziggy vinkla/hashids
     ```
  * Update __composer.json__
    ```
    "name": "gitzjoey/dcslab",
    "type": "project",
    "description": "DCSLab - Laravel Always Updated ERP System",
    "keywords": ["ERP", "framework", "laravel", "gitzjoey"],

    ...

       "psr-4": {
           "Tests\\": "tests/",
           "Tests\\Unit\\Service\\": "tests/Unit/Service/",
           "Tests\\Feature\\API\\": "tests/Feature/API/"
       }
    ```
  * Update README.md
  * Install Breeze
    ```
    php artisan breeze:install api
    ```
  * Install Vendor
    ```
    1. 
       php artisan vendor:publish --provider="Cmgmyr\Messenger\MessengerServiceProvider"
     
    2. 
       php artisan vendor:publish --provider="Intervention\Image\ImageServiceProviderLaravelRecent"

    3.
       php artisan vendor:publish --tag="laratrust"
       php artisan vendor:publish --tag="laratrust-seeder"

       php artisan laratrust:setup 
       php artisan laratrust:seeder 

    4.
       php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider"
 
    5.
       php artisan vendor:publish --provider="Vinkla\Hashids\HashidsServiceProvider"
    ```
  * Copy Sources
  * Config
    ```
    1. app.php
 


    2. broadcasting.php



    3. database.php



    4. hashids.php



    5. laratrust_seeder.php



    6. logging.php



    ```
  * Update after copy sources
    ```
    1. Kernel.php
   


    2. AppServiceProvider.php



    3. EventServiceProvider.php



    ```

# Web (Vue)
  1. Clone & initial commit
  2. Update __package.json__