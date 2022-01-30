# Setup
  * Make sure php already installed
    ```
    $ php -v
    ```
  * Download composer
    ```
    $ cd ~
    $ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
    ```
  * Install
    ```
    $ php -r "if (hash_file('sha384', 'composer-setup.php') === '$(wget -qO - https://composer.github.io/installer.sig)') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
    $ php composer-setup.php --install-dir=/usr/bin --filename=composer
    $ php -r "unlink('composer-setup.php');"
    ```
  * Check Composer
    ```
    $ composer -v
    ```