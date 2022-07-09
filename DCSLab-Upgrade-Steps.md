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
    ```
    1. database
       a. factories
       b. migrations
       c. seeders
    2. lang
    3. stubs
    4. app
       a. Actions
       b. Console/Commands
       c. Enums
       d. Events
       e. Http [Controllers, Requests, Resources]
       f. Listeners
       g. Models
       h. Policies
       i. Rules
       j. Services
       k. Traits
    ```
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
  * NPM Install
    ```
    npm install --save-dev lodash postcss postcss-advanced-variables postcss-import tailwindcss @tailwindcss/forms axios cssnano autoprefixer

    npm install @left4code/tw-starter @vee-validate/i18n @vee-validate/rules dayjs laravel-echo litepicker lucide-vue-next pinia pusher-js simplebar tippy.js toastify-js tom-select@^1.7.5 vee-validate vue-i18n vue-router vue-router-multiguard ziggy-js
    ```
  * Update README.md