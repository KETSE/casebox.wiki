# Apache2 configurations

Install software:
    
    apt-get install apache2 libapache2-mod-fastcgi php-mysql php7.1-mysql

Enable Apache2 modules:
    
    a2enmod proxy_fcgi
    
    a2enmod rewrite

Update Apache2 default virtual host file: 

    nano /etc/apache2/sites-available/000-default.conf

Content:

    <VirtualHost *:80>
        ServerName mydomain.com
        ServerAlias mydomain.com
    
        DocumentRoot /var/www/casebox/web
    
        <Directory /var/www/casebox/web>
            Options FollowSymlinks
            AllowOverride All
            Order Allow,Deny
            Allow from All
            Require all granted
    
            <IfModule mod_rewrite.c>
                RewriteEngine On
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteCond %{REQUEST_FILENAME} !-d
                RewriteRule (.*)? index.php [L,E=PATH_INFO:/$1]
            </IfModule>
        </Directory>
    
        ErrorLog /var/log/apache2/error.log
        CustomLog /var/log/apache2/access.log combined
    </VirtualHost>

Restart Apache2 web server:

    service apache2 restart
