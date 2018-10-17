## Install lighttpd or apache2 
I used lighttpd because i was also using pihole which had already installed and configured lighttpd

`sudo apt-get update`

`sudo apt-get install lighttpd ` 

or 

`sudo apt-get install apache2 libapache2-mod-php7.0`

## Install dependencies

`sudo apt-get install php7.0 mysql-server mysql-client php7.0-mysql php-pear php7.0-gd php-db php7.0-cgi`

## Install freeradius

`sudo apt-get install freeradius freeradius-mysql`

## Install daloRadius

`cd /var/www/html/`

`git clone https://github.com/lirantal/daloradius.git or https://github.com/davlast/daloradius.git`

`mv daloradius/* ./`

### Configure MySQL

`mysql -u root -p`

`CREATE DATABASE radius;`
`quit`

`mysql -u root -p radius < /var/www/html/contrib/db/fr2-mysql-daloradius-and-freeradius.sql`

`mysql -u root -p`

`CREATE USER radius@localhost;`

`SET PASSWORD FOR radius@localhost = PASSWORD('CHANGEYOURPASSWORDHERE');`

`GRANT ALL ON radius.* to radius@localhost;`

`quit`

### Configure daloRadius

`sudo nano /var/www/html/library/daloradius.conf.php`

```
$configValues['CONFIG_DB_HOST'] = 'localhost';
$configValues['CONFIG_DB_PORT'] = '3306';
$configValues['CONFIG_DB_USER'] = 'radius';
$configValues['CONFIG_DB_PASS'] = 'YOURPASSWORDSHOULDGOHERE!';
$configValues['CONFIG_DB_NAME'] = 'radius';
```

### Configure FreeRadius

`sudo nano /etc/freeradius/3.0/mods-available/sql`

Edit the following

```	
driver = "rlm_sql_mysql"
 
 #Connection info:
 server = "localhost"
 port = 3306
 login = "radius"
 password = "YOURUSERPASSWORD"

 # Database table configuration for everything except Oracle
 radius_db = "radius"
```

`cp /etc/freeradius/3.0/mods-available/sql /etc/freeradius/3.0/mods-enabled/sql`

`sudo nano /etc/freeradius/3.0/sites-enabled/default`
	remove # and - on sql only

```	
# See “Authorization Queries” in sql.conf
sql

# See “Accounting queries” in sql.conf
sql

# See “Simultaneous Use Checking Queries” in sql.conf
sql
	
# See “Authentication Logging Queries” in sql.conf
sql
```

`service freeradius stop`

`freeradius -X`

if no errors ctrl-c and continue otherwise check errors

`nano /etc/freeradius/3.0/clients.conf`

```
client 192.168.1.0/24 {
		ipaddr = *   # * for all or ip
        secret = radiussecret
}
```

`service freeradius start`

### Extra info to start after reboot if needed

`systemctl enable freeradius.service`

`systemctl start freeradius.service`


`sudo systemctl stop mysql.service`

`sudo systemctl start mysql.service`

`sudo systemctl enable mysql.service`


`sudo systemctl stop lighttpd.service`

`sudo systemctl start lighttpd.service`

`sudo systemctl enable lighttpd.service`


### if php cgi not working lighttpd 

`sudo lighty-enable-mod fastcgi`

`sudo lighty-enable-mod fastcgi-php`

### verify php
`sudo nano /var/www/html/phpinfo.php`

add

```
'<?php phpinfo(); ?>'
```

save ctrl-o

got to 
http://localhost/phpinfo.php





























