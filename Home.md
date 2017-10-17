# Welcome to the UsbongStore wiki!

## Usbong Store Installation Steps (Ubuntu desktop)

1) `sudo apt-get update`

2) `sudo apt-get install lamp-server^`<br>
--> note: make sure to add `^`

3) `sudo apt-get install phpmyadmin`<br>
--> configuration: https://help.ubuntu.com/lts/serverguide/phpmyadmin.html<br>
--> `sudo a2enconf phpmyadmin.conf`<br>
--> `sudo /etc/init.d/apache2 restart`<br>

4) `sudo apt-get install git`<br>

5) `sudo mkdir /usbong/`<br>

6) `cd /usbong/`<br>

7) `sudo git clone https://github.com/usbong/UsbongStore.git`<br>

8) `sudo mv /usbong/UsbongStore/usbong_store /var/www/html/`<br> 

9) `sudo chown -R -v ubuntu /var/www/html/`<br>

10) `sudo gedit /etc/apache2/apache2.conf`<br>
--> add the following lines of code at the end:<br>
`ServerName localhost`<br>
`Include /etc/phpmyadmin/apache.conf`<br>

11) `sudo a2enmod rewrite`<br>

12) `sudo /etc/init.d/apache2 restart`<br>
--> if the following error is shown, visit: https://ubuntuforums.org/showthread.php?t=2268992
> Restarting web server apache2 AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message

13) `sudo gedit /var/www/html/usbong_store/application/config/config.php`<br>
--> `$config['index_page'] = 'index.php';//'index.php';`

14) `sudo gedit /var/www/html/usbong_store/application/config/database.php`<br>
-->  in `'database' ==> '',` replace `''` with your correct MySQL password.

15) Using a web browser, enter the following URL:<br>
http://localhost/phpmyadmin

16) Create a new database with the name: `usbong_store`

17) Using phpmyadmin, import the newest UsbongStore SQL DB: `usbong_storeYYYYMMDD.sql`<br>
https://github.com/usbong/UsbongStoreApp/tree/master/db

18) Using a web browser, enter the following URL:<br>
http://localhost/usbong_store<br>
<br>
Congratulations! You should now be able to use the Usbong Store in your local environment.