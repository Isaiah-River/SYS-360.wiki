## Overview
## Objectives
## Completing the lab
### Part 01 -
I started this lab by booting up my MariaDB server with the command `sudo systemctl start mariadb`. I then ran the mySQL secure installation with the command `sudo mysql_secure_installation`. Once prompted, I entered the default password for root, and opted to set a new password. I finished the installer selecting yes to the various options. Finally I ran the following commands to ensure MariaDB was enabled at start, and ensured it was running:

```
# Enable MariaDB
sudo systemctl enable mariadb

# Check the status of MariaDB
sudo systemctl status mariadb
```

I took a screenshot for my first deliverable:

![image](https://github.com/user-attachments/assets/9b38966a-ff2f-44d5-8223-7f01d17be876)

