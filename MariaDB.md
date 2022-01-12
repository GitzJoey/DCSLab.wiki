MariaDB is a community-developed, commercially supported fork of the MySQL relational database management system (RDBMS).  
This project is using version 10.6 or Latest

# Installation
  * Adding a Repo  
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
  * Enable and Start the MariaDB services
    ```
    $ systemctl enable --now mariadb
    $ systemctl status mariadb
    ```
  * Securing your MariaDB (after installation)
    ```
    $ mariadb-secure-installation
    ```

# Create Non Root User
  Login to mysql
  ```
   $ mysql -u root -p
  ```
  Create schema, user, and privileges
  ```
   MariaDB [(none)] > CREATE DATABASE 'DCSLab';
   MariaDB [(none)] > SELECT password('password1');
   MariaDB [(none)] > CREATE USER 'user1'@localhost IDENTIFIED BY '*2470C0C06DEE42FD1618BB99005ADCA2EC9D1E19';
   MariaDB [(none)] > GRANT ALL PRIVILEGES ON 'DCSLab'.* TO 'user1'@localhost;
   MariaDB [(none)] > FLUSH PRIVILEGES;
  ```
  Verify User
  ```
   MariaDB [(none)] > SHOW GRANTS FOR 'user1'@localhost;
  ```

# Set Require SSL for root
Create CA certificate
  ```
  $ mkdir /etc/mariadb_ssl
  $ cd /etc/mariadb_ssl

  $ openssl genrsa 2048 > ca-key.pem
   OR
  $ openssl genrsa 4096 > ca-key.pem
  $ openssl req -new -x509 -nodes -days 365000 -key ca-key.pem -out ca-cert.pem
  ```
Create Server Cert
  ```
  $ openssl req -newkey rsa:2048 -days 365000 -nodes -keyout server-key.pem -out server-req.pem
  $ openssl rsa -in server-key.pem -out server-key.pem
  $ openssl x509 -req -in server-req.pem -days 365000 -CA ca-cert.pem -CAkey ca-key.pem -set_serial 01 -out server-cert.pem
  ```
Create Client Cert
  ```
  $ openssl req -newkey rsa:2048 -days 365000 -nodes -keyout client-key.pem -out client-req.pem
  $ openssl rsa -in client-key.pem -out client-key.pem
  $ openssl x509 -req -in client-req.pem -days 365000 -CA ca-cert.pem -CAkey ca-key.pem -set_serial 01 -out client-cert.pem
  ```
Verify Cert
  ```
  $ openssl verify -CAfile ca-cert.pem server-cert.pem client-cert.pem
  ```
edit server.conf
  ```
  $ cd /etc/my.cnf.d/server.conf
  
  [mysqld]
  ssl-ca=/etc/mysql/ssl/ca-cert.pem
  ssl-cert=/etc/mysql/ssl/server-cert.pem
  ssl-key=/etc/mysql/ssl/server-key.pem
  tls_version = TLSv1.2,TLSv1.3

  ```
Change ownership to mysql
  ```
  $ chown -Rv mysql:root /etc/mariadb_ssl
  ```
Restart MariaDB
  ```
  $ systemctl restart mysqld
  ```
Check SSL is enabled
  ```
  $ mysql -u root
  
  MariaDB [(none)] > SHOW VARIABLES LIKE '%ssl%';
  MariaDB [(none)] > STATUS;
  ```