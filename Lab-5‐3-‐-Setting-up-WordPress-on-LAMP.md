# Navigation
## Overview
## Objectives
## Completing the lab 
### Part 01 - Install WordPress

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

I also made sure to find the Authentication Unique Keys and Salts section and populated the keys and salts with the randomly generated ones from `https://api.wordpress.org/secret-key/1.1/salt/`. I saved and exited out of Nano and moved on install WordPress files from under the Apache document root.