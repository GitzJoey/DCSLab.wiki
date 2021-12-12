# Minimal Server Spec

# Server OS
* Rocky Linux 8.5  
  [Download](https://download.rockylinux.org/pub/rocky/8/isos/x86_64/Rocky-8.5-x86_64-dvd1.iso)
* Oracle Linux 8  
  For Oracle Cloud Infrastructure
* centOS Stream 8  
  [Download](http://isoredirect.centos.org/centos/8/isos/x86_64/)

# Required Service
* MariaDB/MySQL
  * MariaDB 10.6  
    * Installations  
      Adding a Repo  
      ```
       $ curl -LsS -O https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
       $ bash mariadb_repo_setup --mariadb-server-version=10.6
      ```
      Repo will be added in `/etc/yum.repos.d/mariadb.repo`

      Reset repo and install
      ```
       $ dnf module reset mariadb -y
       $ dnf install MariaDB-server MariaDB-client MariaDB-backup
      ```
      
      Enable and Start the MariaDB services
      ```
       $ systemctl enable --now mariadb
       $ systemctl status mariadb
      ```
      MariaDB status should be `Active`
    * Setup  
      Start secure installations
      ```
       $ mariadb-secure-installation
      ```

* Apache (httpd)  
  * Installation  
    `$ dnf install httpd`
  * Configuration
* Composer
* PHP
* NodeJS/NPM