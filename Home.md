Welcome to the phpservermonitor wiki!

-------------------------------------------------------------------
      PHPSERVERMONITOR INSTALLTION
-------------------------------------------------------------------
Requirements

To install PHP Server Monitor, your system must meet the below requirements.

    Ubuntu 16.04 LTS
    PHP 5.3.7+
    PHP packages: CURL, MySQL
    MySQL Database
______________________________________
$ sudo apt-get update

$ sudo apt-get install -y apache2 mariadb-server php5.6 php5.6-curl php5.6-mysql php5..6-cli php5.6-xml wget
______________________________________
$ mysql -u root -p

create database phpmonitordb;

grant all on phpmonitordb.* to 'phpmonitoruser'@'localhost' identified by 'phpmonitorpassword';

flush privileges;

exit
______________________________________
$ cd /var/www/html

$ sudo wget https://downloads.sourceforge.net/project/phpservermon/phpservermon/phpservermon-3.2.0.tar.gz

$ sudo tar -zxvf phpservermon-3.2.0.tar.gz

$ sudo  mv phpservermon-3.2.0 phpservermon

$ sudo vi /etc/php/5.6/apache2/php.ini
date.timezone = America/New_York

$ sudo vi /var/www/html/phpservermon/config.php

<?php
define('PSM_DB_PREFIX', 'monitor_');
define('PSM_DB_USER', 'phpmonitoruser');
define('PSM_DB_PASS', 'phpmonitorpassword');
define('PSM_DB_NAME', 'phpmonitordb');
define('PSM_DB_HOST', 'localhost');
define('PSM_DB_PORT', '3306');
define('PSM_DEBUG', true);

$ sudo chown -R www-data:www-data /var/www/html/phpservermon

$ sudo systemctl restart apache2