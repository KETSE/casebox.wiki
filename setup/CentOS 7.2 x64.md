# CentOS 7.2 x64

Nginx, PHP7, MySQL configurations.

Login to CentOS server console.

Update: 
    
    yum update

Upgrade:

    yum upgrade

Create swap partition:

    fallocate -l 4G /swapfile
    chmod 600 /swapfile
    mkswap /swapfile
    swapon /swapfile
    echo '/swapfile   none    swap    sw    0   0' >> /etc/fstab

Install common software:

    yum install -y git wget nano curl sendmail zip lsof

Install redis:

    wget -r --no-parent -A 'epel-release-*.rpm' http://dl.fedoraproject.org/pub/epel/7/x86_64/e/
    rpm -Uvh dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-*.rpm
    yum install -y redis
    systemctl start redis.service
    systemctl enable redis.service

Install JAVA 8:
    
    cd /opt/
    wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u91-b14/jdk-8u91-linux-x64.tar.gz"
    tar xzf jdk-8u91-linux-x64.tar.gz
    cd /opt/jdk1.8.0_91/
    alternatives --install /usr/bin/java java /opt/jdk1.8.0_91/bin/java 2
    alternatives --config java
    alternatives --install /usr/bin/jar jar /opt/jdk1.8.0_91/bin/jar 2
    alternatives --install /usr/bin/javac javac /opt/jdk1.8.0_91/bin/javac 2
    alternatives --set jar /opt/jdk1.8.0_91/bin/jar
    alternatives --set javac /opt/jdk1.8.0_91/bin/javac

JAVA variables:

    echo 'export JAVA_HOME=/opt/jdk1.8.0_91' >> /etc/environment
    echo 'export JRE_HOME=/opt/jdk1.8.0_91/jre' >> /etc/environment
    echo 'export PATH=$PATH:/opt/jdk1.8.0_91/bin:/opt/jdk1.8.0_91/jre/bin' >> /etc/environment
    source /etc/environment
    
Install LibreOffice:

    yum install -y libreoffice-core libreoffice-writer libreoffice-headless yum-utils

Install Python3

    yum install python34

Install unoconv:
    
    git clone http://github.com/dagwieers/unoconv.git /tmp/unoconv
    cd /tmp/unoconv
    make install
    cd ~
    rm -rf /tmp/unoconv

Unoconv startup script: 

    nano /etc/init.d/unoconvd

Content:
    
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
            if [ $(ps ax | grep '/usr/lib64/libreoffice/program/soffice.bin' | grep 'accept=socket,host=127.0.0.1,port=2002;urp;StarOffice.ComponentContext' | wc -l) -gt 0 ]; then
                echo 'Unoconv listener active'
            else
                echo 'Unoconv listener inactive'
            fi
            ;;
        start)
            if [ $(ps ax | grep '/usr/lib64/libreoffice/program/soffice.bin' | grep 'accept=socket,host=127.0.0.1,port=2002;urp;StarOffice.ComponentContext' | wc -l) -gt 0 ]; then
                echo 'Unoconv listener already started.'
            else
                unoconv --listener &
                echo 'Unoconv listener started.'
            fi
            ;;
        stop)
            if [ $(ps ax | grep '/usr/lib64/libreoffice/program/soffice.bin' | grep 'accept=socket,host=127.0.0.1,port=2002;urp;StarOffice.ComponentContext' | wc -l) -gt 0 ]; then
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
    chkconfig unoconvd on

Install Solr:

    mkdir /opt
    cd /tmp
    wget http://www-eu.apache.org/dist/lucene/solr/6.0.1/solr-6.0.1.tgz
    tar xzf solr-6.0.1.tgz solr-6.0.1/bin/install_solr_service.sh --strip-components=2
    ./install_solr_service.sh solr-6.0.1.tgz

Install Nginx:
    
    yum install -y nginx
    systemctl restart nginx.service

Nginx config:

    nano /etc/nginx/nginx.conf

Content:

    user nginx;
    worker_processes auto;
    error_log /var/log/nginx/error.log;
    pid /run/nginx.pid;
    
    events {
        worker_connections 1024;
    }
    
    http {
        log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                          '$status $body_bytes_sent "$http_referer" '
                          '"$http_user_agent" "$http_x_forwarded_for"';
    
        access_log  /var/log/nginx/access.log  main;
    
        sendfile            on;
        tcp_nopush          on;
        tcp_nodelay         on;
        keepalive_timeout   65;
        types_hash_max_size 2048;
    
        include             /etc/nginx/mime.types;
        default_type        application/octet-stream;
    
        include /etc/nginx/conf.d/*.conf;
    }

Install PHP 7:

    rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
    yum update
    yum install -y php70w-cli php70w-cgi php70w-devel php70w-fpm php70w-json php70w-tidy php70w-curl php70w-mbstring php70w-bcmath php70w-common php70w-mysql php70w-pecl-imagick php-mysql php7.1-mysql php70-xml

Configure PHP FPM:

    nano /etc/php-fpm.d/www.conf

Replace the `apache in the user and group with `nginx`:

    ...
    ; Unix user/group of processes
    ; Note: The user is mandatory. If the group is not set, the default user's group
    ;	will be used.
    ; RPM: apache Choosed to be able to access some dir as httpd
    user = nginx
    ; RPM: Keep a group allowed to write in log dir.
    group = nginx
    ...

Install composer:`

    curl -sS https://getcomposer.org/installer | php
    mv composer.phar /usr/local/bin/composer

Install MySQL:

    wget http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm
    yum localinstall mysql57-community-release-el7-7.noarch.rpm
    yum install -y mysql-common mysql-server
    systemctl start mysqld.service
    systemctl enable mysqld.service
    grep 'temporary password' /var/log/mysqld.log

MySQL secure installation:

    mysql_secure_installation

Create casebox database:
    
    mysql -u root -p
    CREATE DATABASE casebox;
    CREATE USER 'casebox'@'localhost' IDENTIFIED BY 'StrongPassword';
    GRANT ALL PRIVILEGES ON casebox.* TO 'casebox'@'localhost';
    FLUSH PRIVILEGES;
    exit

Add nginx http virtual host for Casebox: 

    nano /etc/nginx/conf.d/http_casebox.conf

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
            fastcgi_pass 127.0.0.1:9000;
            fastcgi_split_path_info ^(.+\\.php)(/.*)$;
            include fastcgi_params;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param  HTTPS off;
        }
        error_log /var/log/nginx/http_casebox-error.log;
        access_log /var/log/nginx/http_casebox-access.log;
    }

Add nginx https virtual host for Casebox: 

    nano /etc/nginx/conf.d/https_casebox.conf 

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
            fastcgi_pass 127.0.0.1:9000;
            fastcgi_split_path_info ^(.+\\.php)(/.*)$;
            include fastcgi_params;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param  HTTPS on;
        }
        error_log /var/log/nginx/https_casebox-error.log;
        access_log /var/log/nginx/https_casebox-access.log;
    }

Fix php session directory:

    mkdir -p /var/lib/php/session/
    chown nginx:nginx /var/lib/php/session/

Clone Casebox app:

    git clone https://github.com/KETSE/casebox.git /var/www/casebox/

Import Casebox default database:

    mysql -u root -p casebox < /var/www/casebox/var/backup/cb_default.sql  

Add Solr casebox configsets:

    mkdir -p /var/solr/data/configsets/
    ln -s /var/www/casebox/var/solr/default /var/solr/data/configsets/casebox
    ln -s /var/www/casebox/var/solr/log/ /var/solr/data/configsets/casebox_log
    chown solr:solr -R /var/solr/data/configsets/

Composer update Casebox vendor packages:

    cd /var/www/casebox
    composer update

Setup log:
    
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

Create Casebox solr indexes:

    cd /var/www/casebox
    php bin/console casebox:solr:create --env=default
    php bin/console casebox:solr:update --all=true --env=default
    php bin/console ca:cl --env=default
    php bin/console casebox:min:assets --env=default
    chmod 0777 -R /var/www/casebox/var/cache
    chmod 0777 -R /var/www/casebox/var/logs
    chmod 0777 -R /var/www/casebox/var/files

Restart services:

    systemctl restart nginx.service
    service solr restart

Casebox default username and password:
    
    Username: root
    Password: a



