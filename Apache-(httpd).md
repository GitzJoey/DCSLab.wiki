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

# Create HTTPS 
```
mkdir /etc/httpd/certs
cd /etc/httpd/certs
openssl req -new -newkey rsa:4096 -x509 -sha256 -days 365 -nodes -out apache-certificate.crt -keyout apache.key
```
create the https virtual hosts
```
<VirtualHost *:443>
       ServerName dcslab.dev
       DocumentRoot /var/www/html/DCSLab/public

       <Directory /var/www/html/DCSLab>
              AllowOverride All
       </Directory>
       
       SSLEngine on
       SSLCertificateFile /etc/httpd/certs/apache-certificate.crt
       SSLCertificateKeyFile /etc/httpd/certs/apache.key
</VirtualHost>
```