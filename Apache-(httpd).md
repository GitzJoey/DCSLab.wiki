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

# Create HTTPS using Let's Encrypt
```
$ dnf install python3-certbot-apache -y
$ certbot --apache -d dcslab.duckdns.org
```
For renewal 
```
$ certbot renew --apache
```
Create a cron job for auto renewal
```
$ crontab -e

add
0 1 1 */2 * root certbot -q renew --apache
```