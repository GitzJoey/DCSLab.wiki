The Apache HTTP Server Project is an effort to develop and maintain an open-source HTTP server for modern operating systems including UNIX and Windows.  

Why not NGINX? the goal of this tutorial is just to cater the most default settings to run a laravel apps in webservice, hence Apache is recommended based on the availability in linux distros  

This projects is using Apache 2.4 or latest

# Install apache/httpd
  * Install
    ```
    $ dnf install httpd mod_ssl
    ```
  * Additional 

# Setup the project
  * Project deployment
    ```
    $ cd /var/www/html
    $ git clone http://github.com/GitzJoey/DCSLab.git DCSLab
    $ composer install
    ```
  * Setup .env file
    ```
    $ cp .env.production .env
    $ nano .env
    ```
  * Run installation script
    ```
    $ php artisan app:install
    ```
  * Set shared folder to apache
    ```
    $ chown -R apache:apache bootstrap/
    $ chown -R apache:apache storage/
    ```
  * SELinux  
    By default SELinux is in enforcing mode, to allow apache to write content in storage folder  
    without sacrificing the whole SELinux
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
  * Install
    ```
    $ dnf install python3-certbot-apache -y
    $ certbot --apache -d dcslab.duckdns.org
    ```
  * For renewal 
    ```
    $ certbot renew --apache
    ```
  * Create a cron job for auto renewal
    ```
    $ crontab -e

    add
    0 1 1 */2 * root certbot -q renew --apache
    ```
# After Deployment
  * Optimize Laravel with cache
    ```
    $ sudo -u apache php artisan config:cache
    $ sudo -u apache php artisan route:cache
    $ sudo -u apache php artisan view:cache
    ```