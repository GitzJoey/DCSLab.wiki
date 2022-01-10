* Permission  
  By default, SELinux does not allow Apache to make socket connections. To solve it, should run the following command first: 
  ```
  $ setsebool httpd_can_network_connect=1 
  ```