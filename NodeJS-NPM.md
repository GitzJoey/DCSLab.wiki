# Setup
  * Check and enable the latest NodeJS
    ```
    $ dnf module list nodejs
    $ dnf module reset nodejs
    $ dnf module enable nodejs:20
    ```
  * Install
    ```
    $ dnf install nodejs
    ```
  * Verify
    ```
    $ node --version
    $ npm --version
    ```