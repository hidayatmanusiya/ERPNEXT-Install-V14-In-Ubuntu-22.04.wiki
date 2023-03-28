Update and Upgrade Packages

sudo apt-get update -y && sudo apt-get upgrade -y

Create a new user – (bench user)

sudo adduser [frappe-user]
usermod -aG sudo [frappe-user]
su - [frappe-user] 

sudo apt-get install git

sudo apt-get install python3-dev python3.10-dev python3-setuptools python3-pip python3-distutils

sudo apt-get install python3.10-venv

sudo apt-get install software-properties-common

sudo apt install mariadb-server mariadb-client

sudo apt-get install redis-server

sudo apt-get install xvfb libfontconfig wkhtmltopdf

sudo apt-get install libmysqlclient-dev

sudo mysql_secure_installation

sudo nano /etc/mysql/my.cnf
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4

sudo service mysql restart

sudo apt install curl

curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash

source ~/.profile

nvm install 16.15.0

sudo apt-get install npm

sudo npm install -g yarn

sudo pip3 install frappe-bench

bench init --frappe-branch version-14 frappe-bench

cd frappe-bench

chmod -R o+rx /home/[frappe-user]

bench new-site site1.local

bench get-app payments
bench get-app hrms
bench get-app --branch version-14 erpnext


bench --site site1.local install-app erpnext
bench --site site1.local install-app hrms

bench start

bench use site1.local
bench set-config developer_mode 1
bench --site [site-name] enable-scheduler
bench --site [site-name] set-maintenance-mode off
sudo bench setup production [frappe-user]

bench setup nginx
sudo supervisorctl restart all
sudo bench setup production [frappe-user]


sudo systemctl restart nginx

