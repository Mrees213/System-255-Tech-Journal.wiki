Linux Machine Steps:
Step 1: Confirm your device is on the LAN and then log into blog01.
First Command: "nmtui";
![](![20240405_133324](https://github.com/Mrees213/System-255-Tech-Journal/assets/78110400/b3c5e469-fdab-463e-89cf-e25925f77239))

Next set the name to blog01-morgan.rees.morgan.local and Hit OK.
Second Command:"systemctl restart network";
Third Command: "exit" + Relog into the system


Active Directory Steps:
Go DNS manager and create an A file with its associated PTR file. 

linux blog device step 2:
Command 1: ---> use the command if (centOS)" yum install sssd realmd oddjob-mkhomedir adcli samba-common samba-common-tools
Command 2: ---> Use the command "realm join morgan.local"

Setting up Apache:
Command 1: ---> yum -y install httpd
Command 2: ---> firewall-cmd --zone=public --permanent --add-port 80/tcp
Command 3: ---> firewall-cmd --zone=public --permanent --add-port 443/tcp

Command 4: ---> "systemctl start httpd" do the same with enable and status
Command 5: ---> create index.html
Command 6: ---> firewall-cmd --reload

###PHP Setup.
Command 1: ---> yum install -y php php-mysql
Command 2: ---> systemctl restart httpd

Setting up MySql:
Command 1: ---> yum -y install mariadb-server
Command 2: ---> systemctl start mariadb
Command 3: ---> systemctl enable mariadb.service
Command 4: ---> mysql_secure_installation
Once installation has completed, use the command "mysql -u root -p". This allows you to log into mysql as user root with the password you are about to type
Command 5: ---> "CREATE DATABASE example_database"
Command 6: ---> GRANT ALL ON example_database .* TO 'morgan'@'localhost' IDENTIFIED BY '<password>' WITH GRANT OPTION
Command 7: ---> FLUSH PRIVILEGES


Installing WordPress:
Command 1: ---> yum install php-gd
Command 2: ---> systemctl restart httpd
Command 3: ---> wget http://wordpress.org/latest.tar.gz
Command 4: ---> tar xzvf latest.tar.gz
Command 5: ---> sudo rsync -avP ~/wordpress/ /var/www/html/
Command 6: ---> mkdir /var/www/html/wp-content/uploads
Command 7: ---> sudo chown -R apache:apache /var/www/html/*


Setting up Wordpress:
Command 1: ---> cd /var/www/html
Command 2: ---> cp wp-config-sample.php wp-config.php
Command 3: ---> vi wp-config.php

Change the DB_Name, DB_USER, and DB_Password to the db name and user you created when setting-up mysql.

Command 4: ---> system restart httpd

Updating PHP:
When I used my web browser to connect to wordpress, it said php needed to be version 7. I followed the instructions found at https://unihost.com/help/how-to-update-php-centos-7/ to update the php version. Then I could launch the wordpress interface. 

Creating a Post:
Then I followed the instructions in this tutorial  https://ubuntu.com/tutorials/install-and-configure-wordpress#8-write-your-first-post to create my first post. 