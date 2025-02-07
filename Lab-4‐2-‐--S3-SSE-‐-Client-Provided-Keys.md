# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * Part 01 -
* [Deliverables](#deliverables)
## Overview
## Objectives
## Completing the lab
### Part 01 - Setting AWS CLI access

### Part 02 - Verifying OpenSSL, and generating a key
To start I downloaded the OpenSSL binaries, extracted the folder, navigated to the openssl-0.9.8h-1-bin\bin folder, and ran the command `.\openssl version` to verify that OpenSSL is working:

![image](https://github.com/user-attachments/assets/f3985ed8-b604-49f5-bc86-d856ddf798af)

I then ran the command `.\openssl enc -aes-128-cbc -k secret -P` to create an encryption key, making sure to save my key somewhere.