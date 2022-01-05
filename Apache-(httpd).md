# Setup

# Project Deployment
```
$ cd /var/www/html
$ git clone http://github.com/GitzJoey/DCSLab.git DCSLab
$ composer install
```

# Setup .env File
```
$ cp .env.production .env
$ nano .env
```

# Run Installation
```
$ php artisan app:install
```

# Set shared folder to apache
```
$ chown -R apache:apache bootstrap/
$ chown -R apache:apache storage/
```

# SELinux - allow httpd to write content in storage folder
```
$ cd /var/www/html/DCSLab
$ chcon -R -t httpd_sys_rw_content_t storage/
```