# 1. Login to server
- Download, and Install PuTTy from: [link](http://www.putty.org/).
- Input IP of Server: 10.224.152.244, and click Open.
- Username: cybozu.
- Password: cybozu.

# 2. Install Apache, Mysql, and PHP on server:
- Do follow [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04#step-1-install-apache-and-allow-in-firewall).

# 3. Clone Project Responsitory to Server:
Follow command:
```
cd /var/www/
sudo git clone https://github.com/cvn-intern-2017/cus.git
```

Optional: `sudo chmod -R 777 'cus'`

# 4. Config root directory and enable mod_rewrite for server:
- B1: ``sudo vi /etc/apache2/apache2.conf``
- B2: Edit line: `<Directory /var/www/>` to `<Directory /var/www/cus/>` and `AllowOverride None` of this scope to `AllowOverride All`
- B3: `sudo vi /etc/apache2/sites-available/000-default.conf`
- B4: Edit line `DocumentRoot /var/www/` to `DocumentRoot /var/www/cus/`
- B5: `sudo a2enmod rewrite`.

# 5. Import File .sql to database:
* Login mysql -> create database
* Exit mysql `exit`
* Import file .sql `mysql -u root -p cus < /<path của file cus.sql>/cus.sql`
* Edit file `config.ini` in folder configure
