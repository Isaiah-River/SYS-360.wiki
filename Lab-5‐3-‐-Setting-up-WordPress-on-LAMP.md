# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Downloading WordPress, and setting up my database](#part-01---downloading-wordpress-and-setting-up-my-database)
    * [Part 02 - Creating and editing the wp-config.php file](#part-02---creating-and-editing-the-wp-configphp-file)
    * [Part 03 - Allowing WordPress to use permalinks](#part-03---allowing-wordpress-to-use-permalinks)
    * [Part 04 - Installing the PHP graphics drawing library](#part-04---installing-the-php-graphics-drawing-library)
    * [Part 05 - Fixing file permissions for the Apache web server](#part-05---fixing-file-permissions-for-the-apache-web-server)
* [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/assets/78eacb8c-59d9-4c9b-bf9a-2888ed4ef082), I installed and configured WordPress on my LAMP stack, installed the PHP graphics drawing library, and did some further configuration on my web server.

## Objectives
## Completing the lab 
### Part 01 - Downloading WordPress, and setting up my database

To start this lab, I began by getting the latest WordPress download and connecting to my database. I did this with the following commands:

```
# Get the latest version of WordPress
wget https://wordpress.org/latest.tar.gz

# Unzip and unarchive the installation package. 
tar -xzf latest.tar.gz

# Log in to the database server as the root user
mysql -u root -p
```

After logging into my database, I ran the following commands to create a user and a database:

```
# Create a user
CREATE USER 'isaiah'@'localhost' IDENTIFIED BY 'your_strong_password';

# Create a database
CREATE DATABASE `wordpress-db`;

# Grant full privileges for your database to the isaiah WordPress
GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "isaiah"@"localhost";

# Flush the database privileges to pick up all of the changes
FLUSH PRIVILEGES;

# Exit the mysql client
exit
```

### Part 02 - Creating and editing the wp-config.php file

For this next part, I needed to edit my WordPress config file. To do so I ran the following commands:

```
# Copy the WordPress sample config file
cp wordpress/wp-config-sample.php wordpress/wp-config.php

# Edit the new copy
nano wordpress/wp-config.php
```
Once in here I adjusted the following lines:

```
# Set the database I will be using
define('DB_NAME', 'wordpress-db');
# Set the user I will be using 
define('DB_USER', 'isaiah');
# Set that user's password
define('DB_PASSWORD', 'your_strong_password');
```

I also made sure to find the Authentication Unique Keys and Salts section and populated the keys and salts with the randomly generated ones from `https://api.wordpress.org/secret-key/1.1/salt/`. I saved and exited out of Nano and moved on install WordPress files under Apache by running the command `cp -r wordpress/* /var/www/html/`

### Part 03 - Allowing WordPress to use permalinks

For this next part I went to allow WordPress to use Apache .htaccess files. I did this by first editing the httpd.conf file by running the command `sudo vim /etc/httpd/conf/httpd.conf`. Here I adjusted `<Directory "/var/www/html">` section, changing `AllowOverride None` to `AllowOverride All`

![image](https://github.com/user-attachments/assets/9edd3811-4fba-4d06-b913-e4f09d7a55a7)

I saved and exited out of vim, and moved to the next section

### Part 04 - Installing the PHP graphics drawing library 

For this part I needed to install the PHP graphics drawing library to allow me to modify images in case I needed to adjust my WordPress banner. I did this with the following commands:

```
sudo yum install php-gd
sudo yum list installed | grep PHP
```
![image](https://github.com/user-attachments/assets/aafef775-be4d-41dc-b900-9a67fe542b4c)

### Part 05 - Fixing file permissions for the Apache web server

For this next part, I needed to ensure that my file permissions were correct for my WordPress install, I did this by running the following commands:

```
# Grant file ownership of /var/www and its contents to the apache user
sudo chown -R apache /var/www

# Grant group ownership of /var/www and its contents to the apache group
sudo chgrp -R apache /var/www

# Change the directory permissions of /var/www and its subdirectories to add group write permissions and to set the group ID on future subdirectories.
sudo chmod 2775 /var/www 
find /var/www -type d -exec sudo chmod 2775 {} \;

# Recursively change the file permissions of /var/www and its subdirectories to add group write permissions
find /var/www -type f -exec sudo chmod 0664 {} \;

# Restart the Apache web server to pick up the new group and permissions
sudo systemctl restart httpd

# ensure that the httpd and database services start at every system boot
sudo systemctl enable httpd && sudo systemctl enable mariadb
```

After this, I navigated to my webpage at `http://ec2-98-81-253-67.compute-1.amazonaws.com/`, and ran through the setup for Wordpress. I took a screenshot of my site afterward for my first deliverable, and submitted the URL for my second deliverable:

![image](https://github.com/user-attachments/assets/bbd2b189-2407-4d1e-82cf-d93f838383f8)
 