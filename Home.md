sudo apt-get update -y && sudo apt-get upgrade -y

sudo adduser frappe
sudo usermod -aG sudo frappe
su frappe
cd /home/frappe/


sudo apt-get install git

sudo apt-get install python3-dev python3.10-dev python3-setuptools python3-pip python3-distutils


sudo apt-get install python3.10-venv

sudo apt-get install software-properties-common

sudo apt install mariadb-server mariadb-client

mariadb --version

sudo apt-get install redis-server

sudo apt-get install xvfb libfontconfig wkhtmltopdf

sudo apt-get install libmysqlclient-dev

sudo mysql_secure_installation
sudo service mysql restart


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

pip3 install frappe-bench
bench init --frappe-branch version-14 frappe-bench

cd frappe-bench/
chmod -R o+rx /home/frappe/

bench new-site site1.local


bench get-app --branch version-14 erpnext

bench get-app payments

bench get-app hrms


bench get-app ecommerce_integrations --branch main



bench --site site1.local install-app erpnext

bench --site site1.local install-app payments

bench --site site1.local install-app hrms

bench --site site1.local install-app ecommerce_integrations

bench --site site1.local enable-scheduler
bench --site site1.local set-maintenance-mode off
bench --site site1.local set-config developer_mode 1

sudo bench setup production frappe

bench setup nginx


sudo supervisorctl restart all

sudo bench setup production frappe


