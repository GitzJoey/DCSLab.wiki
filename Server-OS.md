This project prefer to use Linux as Operating System, specifically RedHat flavored distros. 

# Recommended  
  Rocky Linux 9.3  
  [Download](https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.3-x86_64-dvd.iso)

# Optional  
  * Oracle Linux 8  
  For Oracle Cloud Infrastructure
  * CentOS Stream 8  
  [Download](https://mirrors.centos.org/mirrorlist?path=/9-stream/BaseOS/x86_64/iso/CentOS-Stream-9-latest-x86_64-dvd1.iso&redirect=1&protocol=https)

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
