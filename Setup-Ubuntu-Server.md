# Update system
* su -
* apt-get update
* apt-get upgrade -y

#Monit
## Installation
:warning: Do this as root :warning:
* apt-get install monit (make sure this installs in /usr/bin/monit)
* Verify that monit was installed.
```monit summary```

* edit the file /etc/monit/monitrc
Make sure the following lines are set:
```bash
 set httpd port 2812 and
     use address 165.227.18.197  # only accept connection from localhost
     allow 0.0.0.0/0.0.0.0        # allow localhost to connect to the server and
     allow admin:Will2P0we4

monit reload
monit summary
```

# Add user deployer
* Create user deployer with group set to `admin`. This ensures deployer gets root privileges.
```bash 
useradd -m -g admin -s /bin/bash deployer 
```
* Set password
```bash 
passwd deployer
```
#Setup ssh keys for deployer
```bash
mkdir ~/.ssh
chmod 700 ~/.ssh
cd ~/.ssh
touch authorized_keys
chmod 600 authorized_keys
vi authorized_keys
```
* Paste your public key into authorized_keys file
