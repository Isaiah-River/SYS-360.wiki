# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Enable TLS on server](#part-01---enable-tls-on-server)
    * [Part 02 - Testing and hardening my server](#part-02---testing-and-hardening-my-server)
* [Deliverables](#deliverables)

## Overview
## Objectives
## Completing the lab
### Part 01 - Enable TLS on server
To start this lab, I went to the AWS learner's lab, and booted up an EC2 instance of EC2 Amazon Linux (HVM), then ensuring I had the necessary components for a LAMP stack by running the following commands:

```
# Install lamp-mariadb10.2-php7.2 and php7.2 Amazon Linux Extras repositories
sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2

# Install Apache web server, MariaDB, and PHP software packages
sudo yum install -y httpd mariadb-server

# Start the Apache web server
sudo systemctl start httpd

# Configure Apache for boot on a system startup
sudo systemctl enable httpd
sudo systemctl is-enabled httpd

# Change Apache user permissions
sudo usermod -a -G apache ec2-user
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
find /var/www -type f -exec sudo chmod 0664 {} \;

# Enable MariaDB
sudo systemctl enable mariadb

# Install phpMyAdmin
sudo yum install php-mbstring -y
sudo systemctl restart httpd
sudo systemctl restart php-fpm
cd /var/www/html
wget https://files.phpmyadmin.net/phpMyAdmin/5.2.2/phpMyAdmin-5.2.2-all-languages.tar.gz
mkdir phpMyAdmin && tar -xvzf phpMyAdmin-5.2.2-all-languages.tar.gz -C phpMyAdmin --strip-components 1
rm phpMyAdmin-5.2.2-all-languages.tar.gz

# Update packages
sudo yum update -y

# Install Apache mod_ssl
sudo yum install -y mod_ssl
```

At this point I had the necessary requirements for generating certificates. I begun by running the following commands to create a dummy certificate. 

```
cd /etc/pki/tls/certs
sudo ./make-dummy-cert localhost.crt
```

I then edited my SSL configuration by running the command `sudo vi /etc/httpd/conf.d/ssl.conf` to pull up the configuration file. Here I then commented out the `SSLCertificateKeyFile /etc/pki/tls/private/localhost.key` line:

![{F26AE680-B695-4D44-A9D1-BD581C8C3AE8}](https://github.com/user-attachments/assets/dfad83d4-fb01-4ced-be1d-2451f27896df)

I rebooted Apache with `sudo systemctl restart httpd`, and then connected to my webserver via its HTTPS address. I took a screenshot for my first deliverable.

![{7B54A920-CFE2-43ED-B04E-CD59771D6A25}](https://github.com/user-attachments/assets/6a0a304d-15a5-4f3e-9505-2afe2d6cdc34)

### Part 02 - Testing and hardening my server

Next up I navigated to (Qualys SSL Lab)[https://www.ssllabs.com/ssltest/], and ran a test against my address, ensuring to ignore the fact that it uses a self signed certificate. This provided a list of various issues with my site:

![{14C3F27D-B4A1-4BE1-9119-C43BA62539E7}](https://github.com/user-attachments/assets/859109b8-333a-4e71-b987-d63529caa175)

I went to harden my server by first editing my SSL config file by running the command `sudo vi /etc/httpd/conf.d/ssl.conf`, and commenting out the line `#SSLProtocol all -SSLv3`, and adding `SSLProtocol -SSLv2 -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2`. This directive explicitly disables SSL versions 2 and 3, as well as TLS versions 1.0 and 1.1. I then went to modify the list of allowed ciphers. I did this by going back to the configuration file, and found the section with the SSLCipherSuite directive and commented it out.

![{EEC72688-9066-40BF-96A5-6CDCA66D1459}](https://github.com/user-attachments/assets/28e802b3-296d-4835-8d52-0b9ae83b8971)

I then found my OpenSSL, and my Apache version by running the following commands:

```
yum list installed | grep httpd 
yum list installed | grep openssl
```

![{F49E191F-F09C-4DC5-BFB4-28488D4ED869}](https://github.com/user-attachments/assets/d4b1ee97-1e53-4c20-b618-d9ddcc4f9d52)

I then made use of Mozilla SSL Configuration Generator, inputting the version information, to generate a SSL cipher suite directive for my configuration file. I copied the SSLCipherSuite section, and went back to my configuration and pasted it in. I then scrolled up, and ensured to uncomment `#SSLHonorCipherOrder on`. I saved and quit, and restarted Apache. I ran my Qualys SSL Lab test again, this time with a much better grade.

I took a screenshot for my second deliverable:

![image](https://github.com/user-attachments/assets/5e4f4785-1b6c-4beb-954b-c871264d7801)
