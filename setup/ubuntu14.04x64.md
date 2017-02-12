# Ubuntu 14.04x64

Login to ubuntu server console.

![apt update](../img/image00.png)

Update:

    apt-get update
    
Upgrade:    

    apt-get upgrade -y    

Create swap partition:

    fallocate -l 4G /swapfile
    
    chmod 600 /swapfile
    
    mkswap /swapfile
    
    swapon /swapfile
    
    echo '/swapfile   none    swap    sw    0   0' >> /etc/fstab

Install common software:

    apt-get install -y git wget nano curl imagemagick software-properties-common sendmail mailutils zip
    
Install Redis server:
    
    apt-get install redis-server
    
Install JAVA 8:
    
    add-apt-repository ppa:webupd8team/java
    
    apt-get update
    
    apt-get install -y oracle-java8-installer ca-certificates oracle-java8-set-default

![JAVA8 install](../img/image06.png)

Install LibreOffice:

    apt-get install -y libreoffice-core libreoffice-common libreoffice-writer libreoffice-script-provider-python
    
Install unoconv:
    
    git clone http://github.com/dagwieers/unoconv.git /tmp/unoconv
    
    cd /tmp/unoconv
    
    make install
    
    rm -rf /tmp/unoconv

Unoconv startup script:

    nano /etc/init.d/unoconvd

Script content:
    
    ### BEGIN INIT INFO
    # Provides: unoconvd
    # Required-Start: $network
    # Required-Stop: $network
    # Default-Start: 2 3 4 5
    # Default-Stop: 0 1 6
    # Description: unoconvd Converting documents
    ### END INIT INFO
    #!/bin/sh
    case "$1" in
        status)
            if [ $(ps ax | grep '/usr/lib/libreoffice/program/soffice.bin' | grep 'accept=socket,host=127.0.0.1,port=2002,tcpNoDelay=1;urp;StarOffice.ComponentContext' | wc -l) -gt 0 ]; then
                echo 'Unoconv listener active'
            else
                echo 'Unoconv listener inactive'
            fi
            ;;
        start)
            if [ $(ps ax | grep '/usr/lib/libreoffice/program/soffice.bin' | grep 'accept=socket,host=127.0.0.1,port=2002,tcpNoDelay=1;urp;StarOffice.ComponentContext' | wc -l) -gt 0 ]; then
                echo 'Unoconv listener already started.'
            else
                /usr/bin/python3 /usr/bin/unoconv --listener &
                echo 'Unoconv listener started.'
            fi
            ;;
        stop)
            if [ $(ps ax | grep '/usr/lib/libreoffice/program/soffice.bin' | grep 'accept=socket,host=127.0.0.1,port=2002,tcpNoDelay=1;urp;StarOffice.ComponentContext' | wc -l) -gt 0 ]; then
                killall soffice.bin
                echo 'Unoconv listener stopped.'
            else
                echo 'Unoconv not running.'
            fi
            ;;
        restart)
            $0 stop
            sleep 1
            $0 start
            ;;
        *)
            echo 'Usage: /etc/init.d/unoconvd {start|stop|restart|status}'
            exit 1
            ;;
    esac
    
Start unoconvd service:

    chmod +x /etc/init.d/unoconvd
    
    service unoconvd start
    
    update-rc.d unoconvd defaults
    
Install Apache Solr:
    
    mkdir /opt
    
    cd /tmp
    
    wget http://archive.apache.org/dist/lucene/solr/6.0.1/solr-6.0.1.tgz
    
    tar xzf solr-6.0.1.tgz solr-6.0.1/bin/install_solr_service.sh --strip-components=2
    
    ./install_solr_service.sh solr-6.0.1.tgz
    
Install Nginx:

    apt-get install nginx
    
    rm /etc/nginx/sites-enabled/default
    
    service nginx restart

Install PHP7:

    export LANGUAGE=en_US.UTF-8
    
    export LANG=en_US.UTF-8
    
    export LC_ALL=en_US.UTF-8
    
    add-apt-repository ppa:ondrej/php
    
    apt-get update
    
    apt-get install -y php7.0-cli php7.0-cgi php7.0-dev php7.0-fpm php7.0-json php7.0-tidy php7.0-curl php7.0-mbstring php7.0-bcmath php7.0-common php7.0-mysql php-imagick php7.0-xml php-mysql php7.1-mysql

Install composer:

    cd /tmp
    
    curl -sS https://getcomposer.org/installer | php
    
    mv composer.phar /usr/local/bin/composer

Install MySQL:

    apt-get install mysql-common mysql-client mysql-server
    
![MySQL install](../img/image05.png)    
    
Create CaseBox database:
    
    mysql -u root -p
    
    CREATE DATABASE casebox;
    CREATE USER 'casebox'@'localhost' IDENTIFIED BY 'StrongPassword';
    GRANT ALL PRIVILEGES ON casebox.* TO 'casebox'@'localhost';
    FLUSH PRIVILEGES;
    exit

Add nginx http virtual host for CaseBox:

    nano /etc/nginx/sites-available/http_casebox.conf
    
Content:
    
    server {
        listen 80;
        server_name _;
        root /var/www/casebox/web;
        rewrite ^/index\\.php/?(.*)$ /$1 permanent;
        location / {
            index index.php;
            try_files $uri @rewriteapp;
        }
        location @rewriteapp {
            rewrite ^(.*)$ /index.php/$1 last;
        }
        location ~ ^/(index)\\.php(/|$) {
            fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
            fastcgi_split_path_info ^(.+\\.php)(/.*)$;
            include fastcgi_params;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param  HTTPS off;
        }
        error_log /var/log/nginx/http_casebox-error.log;
        access_log /var/log/nginx/http_casebox-access.log;
    }
    
Add nginx https virtual host for CaseBox:
    
    nano /etc/nginx/sites-available/https_casebox.conf    
    
Content:

    server {
        listen 443;
        server_name _;
        root /var/www/casebox/web;
        rewrite ^/index\\.php/?(.*)$ /$1 permanent;
        ssl on;
        ssl_certificate /var/www/casebox/var/ssl/ssl-cert.pem;
        ssl_certificate_key /var/www/casebox/var/ssl/ssl-cert.key;
        location / {
            index index.php;
            try_files $uri @rewriteapp;
        }
        location @rewriteapp {
            rewrite ^(.*)$ /index.php/$1 last;
        }
        location ~ ^/(index)\\.php(/|$) {
            fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
            fastcgi_split_path_info ^(.+\\.php)(/.*)$;
            include fastcgi_params;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param  HTTPS on;
        }
        error_log /var/log/nginx/https_casebox-error.log;
        access_log /var/log/nginx/https_casebox-access.log;
    }
    
Enable nginx virtual hosts:
    
    ln -s /etc/nginx/sites-available/http* /etc/nginx/sites-enabled/
        
Clone CaseBox app:
        
    git clone https://github.com/KETSE/casebox.git /var/www/casebox/
            
Import CaseBox default database:

    mysql -u root -p casebox < /var/www/casebox/var/backup/cb_default.sql

Add Solr CaseBox configsets:

    mkdir -p /var/solr/data/configsets/
    
    ln -s /var/www/casebox/var/solr/default /var/solr/data/configsets/casebox
    
    ln -s /var/www/casebox/var/solr/log/ /var/solr/data/configsets/casebox_log
    
    chown solr:solr -R /var/solr/data/configsets/

Composer update CaseBox vendor packages:

    cd /var/www/casebox
    
    composer update
    
Output:

    ...
    Creating the "app/config/default/parameters.yml" file
    Some parameters are missing. Please provide them.
    core_name (default):
    locale (en):
    secret (null): 12345678
    server_name (null): mycasebox.com
    prefix (cb):
    db_host (127.0.0.1):
    db_port (3306):
    db_name (null): casebox
    db_user (null): casebox
    db_pass (null): StrongPassword
    solr_schema (http):
    solr_host (127.0.0.1):
    solr_port (8983):
    solr_core (null): casebox
    solr_core_log (null): casebox_log
    solr_username (null):
    solr_password (null):
    session.lifetime (4320):
    admin_email (null): info@mycasebox.com
    sender_email (null): no-reply@mycasebox.com
    comments_pass (null):
    mailer_transport (smtp):
    mailer_host (127.0.0.1):
    mailer_user (null):
    mailer_password (null):
    convert_doc_unoconv_cmd ('/usr/bin/python3 /usr/bin/unoconv'):
    convert_doc_url ('http://convert.devops.site/document/convert'):
    converter (api): unoconv
    redis_host (127.0.0.1):
    redis_port (6379):
    ...

![Casebox setup log](../img/image04.png)

Create CaseBox Apache Solr indexes:

    cd /var/www/casebox
    
    php bin/console casebox:solr:create --env=default
    
    php bin/console casebox:solr:update --all=true --env=default
    
    php bin/console ca:cl --env=default
    
    php bin/console casebox:min:assets --env=default
    
    chmod 0777 -R /var/www/casebox/var/cache
    
    chmod 0777 -R /var/www/casebox/var/logs
    
    chmod 0777 -R /var/www/casebox/var/files

Restart services:

    service nginx restart
    
    service solr restart

Access CaseBox page:

![Casebox setup log](../img/image01.png)