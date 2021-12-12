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
