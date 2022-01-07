# Version  
  10.6 or Latest
 
# Adding a Repo  
  ```
   $ curl -LsS -O https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
   $ bash mariadb_repo_setup --mariadb-server-version=10.6
  ```
  Repo will be added in `/etc/yum.repos.d/mariadb.repo`
  ```
    $ dnf module reset mariadb -y
  ```
  Reset the repo
  
# Install
  ```
    $ dnf install MariaDB-server MariaDB-client MariaDB-backup
  ```
# Enable and Start the MariaDB services
  ```
   $ systemctl enable --now mariadb
   $ systemctl status mariadb
  ```

# Setup
  ```
   $ mariadb-secure-installation
  ```

# Create Non Root User
  Create User
  ```
   $ mysql -u root -p
   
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
  ```

  ```