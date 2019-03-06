:warning: Do this as deployer :warning:

# Installing dependencies for Ruby & Rails

## Adding Node.js 10 repository
```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```
# Adding Yarn repository
```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo add-apt-repository ppa:chris-lea/redis-server
```
# Refresh our packages list with the new repositories
```
sudo apt-get update
```
# Install our dependencies for compiiling Ruby along with Node.js and Yarn
```
sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev dirmngr gnupg apt-transport-https ca-certificates redis-server redis-tools nodejs yarn
```

# Install Postgresql
```
sudo apt-get install postgresql postgresql-contrib libpq-dev
```

# Install RVM

* Login as deployer
* Run this command
```bash 
curl -sSL https://get.rvm.io | sudo bash -s stable
```
* Make sure rvm is deployed to /usr/local/rvm
* Switch to root user and add all users that will be using rvm to the group rvm, by running
```bash 
usermod -a -G rvm deployer
```

* Logout all users and exit from ssh
* Log back in and check if rvm works for the desired users.
Login as each user in-turn and check if the command rvm works.

# Install ruby

* Login as deployer
* Run
```bash 
rvm install ruby-2.6.1
```
* Make sure it is set as the default ruby.
```bash 
rvm use ruby-2.6.1 --default
```
# Install Nginx & Passenger

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7

sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger bionic main > /etc/apt/sources.list.d/passenger.list'

sudo apt-get update

sudo apt-get install -y nginx-extras libnginx-mod-http-passenger

if [ ! -f /etc/nginx/modules-enabled/50-mod-http-passenger.conf ]; then sudo ln -s /usr/share/nginx/modules-available/mod-http-passenger.load /etc/nginx/modules-enabled/50-mod-http-passenger.conf ; fi

sudo ls /etc/nginx/conf.d/mod-http-passenger.conf
```

## Set passenger-ruby path in mod-http-passenger.conf
```
passenger-config --ruby-command
```
Copy paste the result of this command into the file mod-http-passenger.conf
```
sudo service nginx start
```
You should now be able to see the nginx welcome page. 

# Install ssl certs via Lets Encrypt certbot
```
sudo apt-get install software-properties-common
sudo add-apt-repository universe
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot python-certbot-nginx
```

## Create new cert only
```
sudo certbot --nginx certonly
```

# Create ssh keypair for github
```
ssh-keygen -t rsa -b 4096 -C "sunil.pissaye@gmail.com"
```
Leave the file names as default i.e id_rsa id_rsa.pub 
Add the public key to github repository as deploy key.