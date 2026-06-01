# deploy
# webmin
wget
dpkg -i
apt install -f
akses :10000 (root admin)

# LAMP
apt install apache2 mariadb-server php-fpm
a2enmod proxy_fcgi
a2enconf php8.4-fpm
bikin file info.php
systemctl restart apache2
apt install php-mysql
apt install openssl
a2enmod ssl
mkdir ssl
cd ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout self.key -out self.crt
nano /etc/apache2/sites-available/default-ssl.conf
/root/ssl/self.crt
/root/ssl/self.key
a2ensite default-ssl.conf
# kalo ssl ga muncul, paksa masukkin ke file apache(?)

# promotheus & grafana
apt install promotheus promotheus-node-exporter
akses :9090
wget (grafana)
akses :3000
1860

# wordpress
mariadb - (pw, user) nasya
BLOK SEMUA!
up file wordpress zip - extract - rename - akses 
blok - paste + buat file wp-config.php (var/www/html/nasya)
jalanin
