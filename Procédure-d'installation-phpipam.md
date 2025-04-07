# Procédure d'installation phpipam

## Installation des requierements 

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install apache2
sudo apt-get install mysql-server

sudo apt-get install php libapache2-mod-php php-mysql php-pdo php-gmp php-ldap php-xml php-json php-mbstring php-cli php-pear php-gd php-curl

sudo apt-get install php-dev php-pear build-essential

sudo pecl install gettext

echo "extension=gettext.so" | sudo tee -a /etc/php/8.3/apache2/conf.d/20-gettext.ini

sudo a2enmod rewrite

sudo systemctl restart apache2
```

## Clone du répertoire git

```bash
sudo git clone --recursive https://github.com/phpipam/phpipam.git /var/www/phpipam
``` 

## Copie du fichier configuration php

`sudo cp config.dist.php config.php`


## Mettre à jour le site apache

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```
```conf
<VirtualHost *:80>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/phpipam


        <Directory /var/www/phpipam>
                Options Indexes FollowSymLinks
                AllowOverride All
                Require all granted
        </Directory>


        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## Création de la database

```SQL
CREATE DATABASE phpipam;
```
```bash
sudo mysql -u root -p phpipam < db/SCHEMA.sql
```
```SQL
CREATE USER 'phpipam'@'localhost' IDENTIFIED WITH mysql_native_password BY 'phpipamadmin';
GRANT ALL PRIVILEGES ON phpipam.* TO 'phpipam'@'localhost';
FLUSH PRIVILEGES;
```
## Connection dans la page web
Username : Admin  
Password : ipamadmin  
New password : Test1234