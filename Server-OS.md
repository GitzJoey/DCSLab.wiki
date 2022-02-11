This project prefer to use Linux as Operating System, specifically RedHat flavored distros. 

# Recommended  
  Rocky Linux 8.5  
  [Download](https://download.rockylinux.org/pub/rocky/8/isos/x86_64/Rocky-8.5-x86_64-dvd1.iso)

# Optional  
  * Oracle Linux 8  
  For Oracle Cloud Infrastructure
  * CentOS Stream 8  
  [Download](http://isoredirect.centos.org/centos/8/isos/x86_64/)

# Command List
  * nmtui  
  (Network Manager TUI)  
  * nmcli device status  
  * systemctl restart NetworkManager  
  * dnf update -y  
  * ls -al  
  * Firewall Setting  
    firewall-cmd --zone=public --add-service=mysql --permanent  
    firewall-cmd --reload  
    firewall-cmd --list-all  