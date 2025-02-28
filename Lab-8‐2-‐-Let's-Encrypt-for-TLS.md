# Navigation
# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Setting up a subdomain](#part-01---setting-up-a-subdomain)
    * [Part 02 - Use Certbot to acquire a certificate for your server](#part-02---use-certbot-to-acquire-a-certificate-for-your-server)
* [Deliverables](#deliverables)

## Overview
## Objectives
## Completing the lab
### Part 01 - Setting up a subdomain

To start this lab, I navigated to duckdns.org, signed up, and created a domain. I then set its IP address to my public address for my EC2 instance. I then ran an nslookup on my new domain to see I get a proper response:

![{0F455A7E-1EBC-4EE9-846A-E4946BA4FD59}](https://github.com/user-attachments/assets/20599501-a4ee-456a-81e6-d19d96d346a5)

### Part 02 - Use Certbot to acquire a certificate for your server

At this point I went to install CertBot, I first had to download the dependencies, which I did by running the following commands:

```
# Navigate to my home directory
cd /home/ec2-user

# Download EPEL 
sudo wget -r --no-parent -A 'epel-release-*.rpm' https://archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/

# Download repository 
sudo rpm -Uvh archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/epel-release-*.rpm

# Enable EPEL
sudo yum-config-manager --enable epel* 

# Ensure the package has been installed
sudo yum repolist all
```

At this point, I went to edit my Apache config by running the command `sudo vi /etc/httpd/conf/httpd.conf`, and finding the `Listen 80` directive, and adding the following lines:

```
<VirtualHost *:80>
    DocumentRoot "/var/www/html"
    ServerName "ir-sys-360.duckdns.org" 
ServerAlias "ir-sys-360.duckdns.org" 
</VirtualHost>
```

I then restarted Apache. I was now ready to actually install Certbot. I did this with the following commands:

```
sudo yum install -y certbot python2-certbot-apache
sudo certbot
```

I ran through the wizard, and once finished, I was able to navigate to my webpage without any warnings. I took a screenshot for my deliverable:

![{861B2F42-BAA3-4670-9E4E-3C3B1A8D458F}](https://github.com/user-attachments/assets/2be21407-2d5d-4419-8eb8-3acc6e545982)

