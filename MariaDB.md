MariaDB is a community-developed, commercially supported fork of the MySQL relational database management system (RDBMS).  
This project is using version 10.6 or Latest

# Installation
  * Adding a repo  
    ```
    $ curl -LsS -O https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
    $ bash mariadb_repo_setup --mariadb-server-version=10.6
    ```
    Check the repo, it will be added in `/etc/yum.repos.d/mariadb.repo`
  * Reset the repo  
    This to refresh the repo list
    ```
    $ dnf module reset mariadb -y
    ```
    
  * Install
    ```
    $ dnf install MariaDB-server MariaDB-client MariaDB-backup
    ```
  * Enable and start the MariaDB services
    ```
    $ systemctl enable --now mariadb
    $ systemctl status mariadb
    ```
  * Securing your MariaDB (after installation)
    ```
    $ mariadb-secure-installation
    ```

# Create non root user
  * Login local to mysql
    ```
    $ mysql -u root -p
    ```
  * Create schema, user, and privileges
    ```
    MariaDB [(none)] > CREATE DATABASE 'DCSLab';
    MariaDB [(none)] > SELECT password('password1');
    MariaDB [(none)] > CREATE USER 'user1'@localhost IDENTIFIED BY '*2470C0C06DEE42FD1618BB99005ADCA2EC9D1E19';
    MariaDB [(none)] > GRANT ALL PRIVILEGES ON 'DCSLab'.* TO 'user1'@localhost;
    MariaDB [(none)] > FLUSH PRIVILEGES;
    ```
  * Verify user
    ```
    MariaDB [(none)] > SHOW GRANTS FOR 'user1'@localhost;
    ```
# Set require SSL for user
  If you have user with host '%'.  
  * Create directory to store the MariaDB SSL .pem file
    ```
    $ mkdir /etc/mariadb_ssl/
    $ cd /etc/mariadb_ssl/
    ```
  * Create new CA key
    ```
    $ openssl genrsa 4096 > ca-key.pem
    $ openssl req -new -x509 -nodes -days 365000 -key ca-key.pem -out ca-cert.pem
    ```
  * Creating the SSL Certificates
    **Upon filling up the form, make sure the _Common Name_ value is unique.**
    ```
    $ openssl req -newkey rsa:2048 -days 365000 -nodes -keyout server-key.pem -out server-req.pem
    $ openssl x509 -req -in server-req.pem -days 365000 -CA ca-cert.pem -CAkey ca-key.pem -set_serial 01 -out server-cert.pem
    ```
  * Create the Client Certificate
    **Upon filling up the form, make sure the _Common Name_ value is unique.**
    ```
    $ openssl req -newkey rsa:2048 -days 365000 -nodes -keyout client-key.pem -out client-req.pem
    $ openssl rsa -in client-key.pem -out client-key.pem
    $ openssl x509 -req -in client-req.pem -days 365000 -CA ca-cert.pem -CAkey ca-key.pem -set_serial 01 -out client-cert.pem
    ```
    
