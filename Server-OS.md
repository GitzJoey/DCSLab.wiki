This project prefer to use Linux as Operating System, specifically RedHat flavored distros. 

# Recommended  
  Rocky Linux 8.5  
  [Download](https://download.rockylinux.org/pub/rocky/8/isos/x86_64/Rocky-8.5-x86_64-dvd1.iso)

# Optional  
  * Oracle Linux 8  
  For Oracle Cloud Infrastructure
  * CentOS Stream 8  
  [Download](http://isoredirect.centos.org/centos/8/isos/x86_64/)

# Installation Step
  * Install Minimal No GUI (Recommended)  
  * Set Date  
    [How to Set or Change Time Zone on Rocky Linux](https://linuxstoney.com/how-to-set-or-change-time-zone-on-rocky-linux-8-4/#:~:text=If%20you%20are%20running%20an,%2Fusr%2Fshare%2Fzoneinfo%20.)

# Command List
  * Network Manager TUI  
    ```
    nmtui  
    ```
  * Check Network Device Information  
    ```
    nmcli device status  
    ```
  * Restart Network Service  
    ```
    systemctl restart NetworkManager  
    ```
  * Download & Install System Update  
    ```
    dnf update -y  
    ```
  * List All Files  
    ```
    ls -al  
    ```
  * Show Content Of MariaDB Repo 
    ```
    cat /etc/yum.repos.d/mariadb.repo
    ```
