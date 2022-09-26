Steps when major changes (either Laravel or Vue) happen.

# Root (DCSLab) folder
  * Create __README.md__ and update the contents
  * Create __CHANGELOG.md__ and update the contents
  * Create .gitignore
    ```
    /.vscode
    ```
  * Clone Laravel
    ```
    composer create-project laravel/laravel api
    ```
  * Create Vue with Vite
    ```
    npm create vite@latest

    √ Project name: ... web
    √ Select a framework: » vue
    √ Select a variant: » JavaScript
    ```

# API (Laravel)
  * Composer install
    ```
    composer require laravel/fortify cmgmyr/messenger doctrine/dbal intervention/image league/flysystem-aws-s3-v3 predis/predis pusher/pusher-php-server santigarcor/laratrust spatie/laravel-activitylog tightenco/ziggy vinkla/hashids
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
  * Remove Unused FrontEnd Files
    ```
    1. package.json
    2. vite.config.js
    3. views/welcome.blade.php
       create .gitkeep file
    4. remove resources/css folder
    5. remove resources/js folder
    ```
  * Install Vendor
    ```
    1. Fortify
    php artisan vendor:publish --provider="Laravel\Fortify\FortifyServiceProvider"

    2. Messenger
    php artisan vendor:publish --provider="Cmgmyr\Messenger\MessengerServiceProvider"
     
    3. Image
    php artisan vendor:publish --provider="Intervention\Image\ImageServiceProviderLaravelRecent"

    4. Laratrust
    php artisan vendor:publish --tag="laratrust"
    php artisan vendor:publish --tag="laratrust-seeder"

    php artisan laratrust:setup 
    php artisan laratrust:seeder 

    5. ActivityLog
    php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider"
 
    6. Hashids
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
    1. app.php
       ```
       a. Enable App\Providers\BroadcastServiceProvider::class,
       b. Add
          App\Providers\FortifyServiceProvider::class,

          Intervention\Image\ImageServiceProvider::class,
          Cmgmyr\Messenger\MessengerServiceProvider::class,
  
          App\Providers\ResponseMacroServiceProvider::class,
       c. Add
          'Image' => Intervention\Image\Facades\Image::class,
       ```
    2. broadcasting.php
       ```         
        'soketi' => [
            'driver' => 'pusher',
            'key' => env('SOKETI_APP_KEY', 'app-key'),
            'secret' => env('SOKETI_APP_SECRET', 'app-secret'),
            'app_id' => env('SOKETI_APP_ID', 'app-id'),
            'options' => [
                'host' => env('SOKETI_HOST', '127.0.0.1'),
                'port' => env('SOKETI_PORT', 6001),
                'scheme' => env('SOKETI_SCHEME', 'http'),
                'encrypted' => true,
                'useTLS' => env('SOKETI_SCHEME') === 'https',
            ],
        ],
       ```
    3. database.php
       ```
            'database' => database_path(env('DB_DATABASE', 'database.sqlite')),


        'mysql' => [
            'driver' => 'mysql',
            'url' => env('DATABASE_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''),
            'unix_socket' => env('DB_SOCKET', ''),
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'prefix_indexes' => true,
            'strict' => true,
            'engine' => null,
            'options' => extension_loaded('pdo_mysql') ? array_filter([
                PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
                PDO::MYSQL_ATTR_SSL_CERT => env('MYSQL_ATTR_SSL_CERT'),
                PDO::MYSQL_ATTR_SSL_KEY => env('MYSQL_ATTR_SSL_KEY'),
            ]) + [PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT => false] : [],
        ],
       ```
    4. hashids.php
       ```
            'salt' => env('APP_KEY'),
            'length' => 12,
       ```
    5. laratrust_seeder.php
       ```
       Copy over.
       ```
    6. logging.php
       ```
        'cachehits' => [
            'driver' => 'single',
            'path' => storage_path('logs/cachehits.log'),
            'level' => 'info',
        ],

        'perfs' => [
            'driver' => 'single',
            'path' => storage_path('logs/performances.log'),
            'level' => 'info',
        ],
       ```
    7. dcslab.php
       ```
       Copy over.
       ```
  * Update after copy sources
    ```
    1. Kernel.php
    2. AppServiceProvider.php
    3. EventServiceProvider.php
    4. routes/*
    ```

# Web (Vue)
  * NPM Install
    ```
    npm install --save-dev @pinia/testing @tailwindcss/forms @vitejs/plugin-vue @vue/test-utils autoprefixer axios c8 cssnano jsdom lodash postcss postcss-advanced-variables postcss-import tailwindcss vite vitest

    npm install @left4code/tw-starter @vee-validate/i18n @vee-validate/rules dayjs laravel-echo litepicker lucide-vue-next pinia pusher-js simplebar tippy.js toastify-js tom-select@^1.7.5 vee-validate vue-i18n vue-router vue-router-multiguard ziggy-js
    ```
  * Update README.md
  * Create env file
    ```
    .env.example & .env.production

    VITE_APP_NAME=DCSLab
    VITE_BACKEND_URL=http://localhost:8000

    VITE_PUSHER_APP_ID=
    VITE_PUSHER_APP_KEY=
    VITE_PUSHER_APP_SECRET=
    VITE_PUSHER_APP_CLUSTER=ap1

    VITE_SOKETI_HOST=
    VITE_SOKETI_PORT=
    VITE_SOKETI_APP_KEY=    
    ```
  * Add entry to .gitignore
    ```
    /.vscode
    .env
    ```