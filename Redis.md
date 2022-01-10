Redis is an in-memory data structure store, used as a distributed, in-memory key–value database, cache and message broker, with optional durability. 
This project is dependent with Redis on the caching

# Installation  
  
# Permission  
  By default, SELinux does not allow Apache to make socket connections. To solve it, should run the following command first: 
  ```
  $ setsebool httpd_can_network_connect=1 
  ```