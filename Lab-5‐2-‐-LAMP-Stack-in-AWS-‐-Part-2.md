# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Secure the database server](#part-01---secure-the-database-server)
    * [Part 02 - Install phpMyAdmin](#part-02---install-phpmyadmin)
* [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/assets/bf5eaeb6-010c-4ec2-a043-ff95bca1e738), in this lab I continued building up my LAMP stack, this time setting up MariaDB, and installing myPHPAdmin.

## Objectives
In this [lab](), 

## Completing the lab
### Part 01 - Secure the database server
I started this lab by booting up my MariaDB server with the command `sudo systemctl start mariadb`. I then ran the mySQL secure installation with the command `sudo mysql_secure_installation`. Once prompted, I entered the default password for root, and opted to set a new password. I finished the installer selecting yes to the various options. Finally I ran the following commands to ensure MariaDB was enabled at start, and ensured it was running:

```
# Enable MariaDB
sudo systemctl enable mariadb

# Check the status of MariaDB
sudo systemctl status mariadb
```

I took a screenshot for my first deliverable:

![image](https://github.com/user-attachments/assets/9b38966a-ff2f-44d5-8223-7f01d17be876)

### Part 02 - Install phpMyAdmin

For this next part I went to install phpMyAdmin. To do so I ran the following commands:

```
# Install the required dependencies
sudo yum install php-mbstring -y

# Restart Apache
sudo systemctl restart httpd

# Restart php-fpm
sudo systemctl restart php-fpm

# Navigate to the Apache document root at /var/www/html
cd /var/www/html

# Download the latest phpMyAdmin release
wget https://files.phpmyadmin.net/phpMyAdmin/5.2.2/phpMyAdmin-5.2.2-all-languages.tar.gz

# Create a phpMyAdmin folder and extract the package into it
mkdir phpMyAdmin && tar -xvzf phpMyAdmin-5.2.2-all-languages.tar.gz -C phpMyAdmin --strip-components 1

# Delete the phpMyAdmin-latest-all-languages.tar.gz tarball
rm phpMyAdmin-5.2.2-all-languages.tar.gz
```

After installing phpMyAdmin, I navigated to `http://ec2-98-81-253-67.compute-1.amazonaws.com/phpMyAdmin/`, and logged in with my credentials. I took a screenshot for my second deliverable:

![image](https://github.com/user-attachments/assets/f4adf21c-4bb4-4af0-bb7a-8a0eaad3f0a4)
