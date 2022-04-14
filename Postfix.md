Postfix is a free and open-source mail transfer agent (MTA) that routes and delivers electronic mail.

# Setup
  * Install the postfix package and open the firewall for smtp
    ```
    $ dnf install -y postfix
    $ firewall-cmd --zone=public --add-service=smtp --permanent
    $ firewall-cmd --reload
    ```
  * Remove sendmail
    ```
    $ dnf remove -y sendmail
    ```
  * Set Postfix as the default Mail Transfer Agent
    ```
    $ alternatives --set mta /usr/sbin/sendmail.postfix
    ```
# Configuration
  * Backup
    ```
    $ mv /etc/postfix/main.cf /etc/postfix/main.cf.bak
    ```
  * Edit the configuration file
    ```
    sudo tee -a /etc/postfix/main.cf > /dev/null <<EOF

    myhostname = $(hostname -f)
    myorigin = \$myhostname
    inet_interfaces = all
    inet_protocols = all
    mydestination = \$myhostname, localhost
    mynetworks = 192.168.1.0/24, 127.0.0.0/8 10.0.0.0/24
    home_mailbox = mail/
    EOF
    ```
# Testing
  * Install the mailx email client
    ```
    $ dnf install -y mailx
    ```
  * Send a test email to your own external email address.  
    Update the hostname in the mailx command to match the instance from which you are sending email
    ```
    $ hostname=$(hostname -f)
    $ echo "External email" | mailx -r root@$hostname -s "Test email subject" admin@example.com
    ```
  * If the email does not appear, you can check the Postfix mail queue
    ```
    $ mailq
    $ tail -f /var/log/maillog
    ```