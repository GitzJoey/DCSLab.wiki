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

# Hosting laravel in virtual host
```
$ touch /etc/httpd/conf.d/vhost.conf
```
vhost.conf
```
<VirtualHost *:80>
       ServerName dcslab.dev
       DocumentRoot /var/www/html/DCSLab/public

       <Directory /var/www/html/DCSLab>
              AllowOverride All
       </Directory>
</VirtualHost>
```

# Hosting multiple laravel project using directory
```
$ touch /etc/httpd/conf.d/directories.conf
```

setup directory
```
Alias /project1 /var/www/html/project1/public
Alias /project2 /var/www/html/project2/public

<Directory /var/www/html/project1>
   AllowOverride All
</Directory>

<Directory /var/www/html/project2>
   AllowOverride All
</Directory>
```

setup the .htaccess in public folder
```
RewriteBase /project1/
```