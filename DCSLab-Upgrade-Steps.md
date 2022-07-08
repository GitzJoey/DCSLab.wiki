Steps when major changes (either Laravel or Vue) happen.

# Root (DCSLab) folder
  1. Create __README.md__ and update the contents
  2. Create __CHANGELOG.md__ and update the contents
  3. Clone Laravel
     ```
     composer create-project laravel/laravel api
     ```
  4. Create Vue with Vite
     ```
     npm create vite@latest

     √ Project name: ... web
     √ Select a framework: » vue
     √ Select a variant: » vue
     ```

# API (Laravel)
  1. Composer install
     ```
     composer require laravel/breeze --dev

     composer require cmgmyr/messenger doctrine/dbal intervention/image league/flysystem-aws-s3-v3 predis/predis pusher/pusher-php-server santigarcor/laratrust spatie/laravel-activitylog tightenco/ziggy vinkla/hashids
     ```
  2. Update __composer.json__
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
  3.
# Web (Vue)
  1. Clone & initial commit
  2. Update __package.json__