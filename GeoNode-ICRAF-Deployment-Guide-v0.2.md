`last update 8 Sep 2015`

##### GeoNode 2.4 beta on clean Ubuntu 14.04 Server (Trusty Tahr) deployment steps
##### Adapted from http://geonode.readthedocs.org/en/latest/tutorials/admin/install/custom_install.html#custom-install
##### Run commands as user with sudo privilege
##### Assuming server has static IP set to 192.168.1.206, adjust all reference below to server IP accordingly
    sudo nano /etc/network/interfaces
        # The loopback network interface
        auto lo
        iface lo inet loopback

        # The primary network interface
        auto eth0
        #iface eth0 inet dhcp
        iface eth0 inet static
        address 192.168.1.206
        netmask 255.255.255.0
        network 192.168.1.0
        broadcast 192.168.1.255
        gateway 192.168.1.1
        dns-nameservers 8.8.8.8 8.8.4.4
    sudo ifdown eth0 && sudo ifup eth0
    ping 8.8.8.8
#### On completion geonode will be accessible at http://192.168.1.206
#### Estimated time to deploy (fast 1 Mbps internet): 1 hour

#### Install pgsql 9.2/9.3 first
    cd ~
    sudo nano /etc/apt/sources.list.d/pgdg.list
        deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo apt-get update
    sudo apt-get -y install postgresql-9.3 postgresql-contrib-9.3

#### Configure postgresql, set postgres user password
    sudo -u postgres psql postgres
        \password postgres
            # enter postgres user password
        \q

#### Add geonode user
    sudo -u postgres createuser -P geonode
        # enter geonode user password

#### Allow remote connection to postgres db
    sudo cp /etc/postgresql/9.3/main/postgresql.conf /etc/postgresql/9.3/main/postgresql.conf.orig
    sudo nano /etc/postgresql/9.3/main/postgresql.conf
        listen_addresses = '*'
    sudo cp /etc/postgresql/9.3/main/pg_hba.conf /etc/postgresql/9.3/main/pg_hba.conf.orig
    sudo nano /etc/postgresql/9.3/main/pg_hba.conf
        local   all             all                                     md5 # (change from peer)
        host    all             all             127.0.0.1/32            md5 # must have this so layer vector import works
        # host    all             all             <remote client IP>/32   md5 # accept connection from one client IP
        host    all             all             0.0.0.0/0               md5 # accept connection from any client IP
    sudo service postgresql restart

#### Install postgis (manually)
    sudo apt-get -y install build-essential postgresql-server-dev-9.3 libxml2-dev libproj-dev libjson0-dev xsltproc docbook-xsl docbook-mathml libgdal1-dev
    wget http://download.osgeo.org/geos/geos-3.4.2.tar.bz2
    wget http://download.osgeo.org/postgis/source/postgis-2.1.5.tar.gz
	tar xvfj geos-3.4.2.tar.bz2
    tar xvzf postgis-2.1.5.tar.gz
	cd geos-3.4.2
    ./configure && make && sudo make install
    cd ..
    cd postgis-2.1.5
    ./configure && make && sudo make install
    sudo ldconfig
    sudo make comments-install

#### Create and setup geonode postgres databases (geonode + geonode-imports)
    sudo -u postgres psql postgres
        CREATE DATABASE geonode;
        GRANT ALL PRIVILEGES ON DATABASE geonode TO geonode;
        CREATE DATABASE "geonode-imports";
        GRANT ALL PRIVILEGES ON DATABASE "geonode-imports" TO geonode;
        \q
    sudo su postgres
        psql -f /usr/share/postgresql/9.3/contrib/postgis-2.1/postgis.sql geonode-imports
        psql -f /usr/share/postgresql/9.3/contrib/postgis-2.1/spatial_ref_sys.sql geonode-imports
        psql -d geonode-imports -c 'GRANT ALL ON geometry_columns TO PUBLIC;'
        psql -d geonode-imports -c 'GRANT ALL ON spatial_ref_sys TO PUBLIC;'
        exit

#### Enable postgis extension
    sudo -u postgres psql geonode
        create extension postgis;
        \q

#### Install geonode package requirements
    sudo apt-get -y install python python-support python-dev python-virtualenv openjdk-6-jre tomcat7 gcc patch zip python-imaging gdal-bin libgeos-dev python-urlgrabber python-pastescript gettext libpq-dev unzip libjpeg-dev libpng-dev python-gdal libproj-dev python-psycopg2 apache2 libapache2-mod-wsgi git-core gettext libxml2-dev libxslt-dev imagemagick

#### Disable default apache2 web page
    sudo a2dissite 000-default.conf
    sudo service apache2 reload

#### Download geonode source from git repo
    cd /var/www
    sudo git clone https://github.com/geoenvo/geonode.git

#### Install geonode's python packages
    cd geonode
    sudo pip --default-timeout=100 install -e .

#### Download geoserver binary files
    sudo paver setup

#### Download my_geonode (uses new layer preview libary)
    cd /var/www
    sudo git clone https://github.com/geoenvo/my_geonode.git
    cd my_geonode
    sudo pip install -r requirements.txt
    # create local_settings.py from sample
    sudo cp my_geonode/local_settings.py.sample my_geonode/local_settings.py
    sudo nano my_geonode/local_settings.py

    ################################################################################
    import os
    from geonode.settings import *

    SITENAME = 'GEONODE'
    SITEURL = 'http://192.168.1.206/'
    TIME_ZONE = 'Asia/Jakarta'
    LANGUAGE_CODE = 'id'
    REGISTRATION_OPEN = False
    ACCOUNT_ACTIVATION_DAYS = 7
    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
    EMAIL_HOST = 'smtp.gmail.com'
    EMAIL_HOST_USER = 'geonodeemail@gmail.com'
    EMAIL_HOST_PASSWORD = 'geonodeemailpassword'
    EMAIL_PORT = 587
    EMAIL_USE_TLS = True
    DEBUG = TEMPLATE_DEBUG = False
    DEBUG_STATIC = False
    RESOURCE_PUBLISHING = True
    NOTIFICATION_QUEUE_ALL = False
    NOTIFICATION_LOCK_LOCATION = '/var/www/geonode'

    INSTALLED_APPS = (
        'icraf_dr',
        'django_comments',
        'mptt',
        'tagging',
        'zinnia',
        'django.contrib.flatpages',
        'ckeditor',
        'extended_flatpages',
        'notification',
    ) + INSTALLED_APPS

    # Django Extended Flatpages settings
    MIDDLEWARE_CLASSES = (
        'django.contrib.flatpages.middleware.FlatpageFallbackMiddleware',
    ) + MIDDLEWARE_CLASSES
    CKEDITOR_UPLOAD_PATH = MEDIA_ROOT + '/editor'
    CKEDITOR_CONFIGS = {
        'default': {
            'toolbar': [
                [ 'Source','-','Save','-', 'Cut','Copy','Paste','PasteText','PasteFromWord','-','Undo','Redo', '-', 'Find','Replace','-','SelectAll'],
                [ 'Bold','Italic','Underline','Strike','Subscript','Superscript','-','RemoveFormat' ] ,'/',
                [ 'NumberedList','BulletedList','-','Outdent','Indent','-','Blockquote','CreateDiv','-','JustifyLeft','JustifyCenter','JustifyRight','JustifyBlock','-','BidiLtr','BidiRtl' ],
                [ 'Link','Unlink' ],
                [ 'Image','Table','HorizontalRule','SpecialChar' ],
                [ 'Format'],
                [ 'TextColor','BGColor', '-', 'Styles','Format','FontSize' ],
                [ 'Maximize', 'ShowBlocks','-','About' ],
            ],
            'format_tags': 'p;h1;h2;h3;h4;h5;h6;pre;address;div',
        },
    }

    # Documents application
    ALLOWED_DOCUMENT_TYPES = [
        'csv', 'doc', 'docx', 'gif', 'jpg', 'jpeg', 'ods', 'odt', 'odp', 'pdf', 'png', 'ppt',
        'pptx', 'rar', 'tif', 'tiff', 'txt', 'xls', 'xlsx', 'xml', 'zip', 'gz', 'dbf'
    ]
    MAX_DOCUMENT_SIZE = 2  # MB
    DOCUMENT_TYPE_MAP = {
        'csv': 'text',
        'txt': 'text',
        'log': 'text',
        'doc': 'text',
        'docx': 'text',
        'ods': 'text',
        'odt': 'text',
        'xls': 'text',
        'xlsx': 'text',
        'xml': 'text',
        'dbf': 'text',

        'gif': 'image',
        'jpg': 'image',
        'jpeg': 'image',
        'png': 'image',
        'tif': 'image',
        'tiff': 'image',

        'odp': 'presentation',
        'ppt': 'presentation',
        'pptx': 'presentation',
        'pdf': 'presentation',

        'rar': 'archive',
        'gz': 'archive',
        'zip': 'archive',
    }

    ALLOWED_HOSTS = ['192.168.1.206']

    DATABASES = {
        'default': {
             'ENGINE': 'django.db.backends.postgresql_psycopg2',
             'NAME': 'geonode',
             'USER': 'geonode',
             'PASSWORD': 'password', # adjust as set above
         },
        # vector datastore for uploads
        'datastore' : {
            'ENGINE': 'django.contrib.gis.db.backends.postgis',
            #'ENGINE': '', # Empty ENGINE name disables 
            'NAME': 'geonode-imports',
            'USER' : 'geonode',
            'PASSWORD' : 'password', # adjust as set above
            'HOST' : 'localhost',
            'PORT' : '5432',
        }
    }

    # OGC (WMS/WFS/WCS) Server Settings
    OGC_SERVER = {
        'default' : {
            'BACKEND' : 'geonode.geoserver',
            'LOCATION' : 'http://localhost:8080/geoserver/',
            'PUBLIC_LOCATION' : 'http://192.168.1.206/geoserver/',
            'USER' : 'admin',
            'PASSWORD' : 'geoserver',
            'MAPFISH_PRINT_ENABLED' : True,
            'PRINT_NG_ENABLED' : True,
            'GEONODE_SECURITY_ENABLED' : True,
            'GEOGIG_ENABLED' : False,
            'WMST_ENABLED' : False,
            'BACKEND_WRITE_ENABLED': True,
            'WPS_ENABLED' : False,
            'LOG_FILE': '%s/geoserver/data/logs/geoserver.log' % os.path.abspath(os.path.join(PROJECT_ROOT, os.pardir)),
            # Set to name of database in DATABASES dictionary to enable
            'DATASTORE': 'datastore', #'datastore',
        }
    }

    # CSW settings
    CATALOGUE = {
        'default': {
            # The underlying CSW implementation
            # default is pycsw in local mode (tied directly to GeoNode Django DB)
            'ENGINE': 'geonode.catalogue.backends.pycsw_local',
            # pycsw in non-local mode
            # 'ENGINE': 'geonode.catalogue.backends.pycsw_http',
            # GeoNetwork opensource
            # 'ENGINE': 'geonode.catalogue.backends.geonetwork',
            # deegree and others
            # 'ENGINE': 'geonode.catalogue.backends.generic',

            # The FULLY QUALIFIED base url to the CSW instance for this GeoNode
            'URL': '%scatalogue/csw' % SITEURL,
            # 'URL': 'http://localhost:8080/geonetwork/srv/en/csw',
            # 'URL': 'http://localhost:8080/deegree-csw-demo-3.0.4/services',

            # login credentials (for GeoNetwork)
            'USER': 'admin',
            'PASSWORD': 'admin',
        }
    }

    # Default preview library
    #LAYER_PREVIEW_LIBRARY = 'geoext'
    ################################################################################

#### Create and initialize geonode database tables
    python manage.py syncdb --noinput

#### Create geonode superuser account
    python manage.py createsuperuser
        # enter admin username
        # enter admin password

#### Fix geonode site name
    python manage.py fixsitename

#### Copy template files to geonode static_root dir
    sudo python manage.py collectstatic
        yes

#### Load icraf_dr app preset data
    python manage.py loaddata icraf_dr/fixtures/icraf_dr.json
    python manage.py loaddata icraf_dr/fixtures/icraf_groups.json
    python manage.py loaddata icraf_dr/fixtures/icraf_flatpages.json

#### Create file upload and doc preview temporary dir
    sudo mkdir -p /var/www/geonode/geonode/uploaded/tmpdoc
    sudo chown www-data -R /var/www/geonode/geonode/uploaded

#### Allow Apache www-data user to write in /var/www
    sudo chown root:www-data /var/www
    sudo chmod g+w /var/www

#### Create apache website config for geonode from sample
    sudo a2enmod wsgi
    sudo a2enmod proxy_http
    sudo cp _configs/apache2/geonode.conf.sample /etc/apache2/sites-available/geonode.conf
    sudo nano /etc/apache2/sites-available/geonode.conf

    ################################################################################
    WSGIDaemonProcess geonode python-path=/usr/local/lib/python2.7/dist-packages user=www-data threads=15 processes=2

    <VirtualHost *:80>
        ServerName 192.168.1.206
        #ServerAlias geonode.*.xip.io
        ServerAdmin admin@localhost.com
        DocumentRoot /var/www/geonode/geonode

        ErrorLog /var/log/apache2/error.log
        LogLevel warn
        CustomLog /var/log/apache2/access.log combined

        WSGIProcessGroup geonode
        WSGIPassAuthorization On
        WSGIScriptAlias / /var/www/my_geonode/my_geonode/wsgi.py

        <Directory "/var/www/geonode/geonode/">
            #Order allow,deny
            #for apache 2.4 http://stackoverflow.com/questions/21551840/forbidden-you-dont-have-permission-to-access-on-this-server
            Require all granted
            Options Indexes FollowSymLinks
            #Allow from all
            IndexOptions FancyIndexing
        </Directory>

        Alias /static/ /var/www/geonode/geonode/static_root/
        Alias /uploaded/ /var/www/geonode/geonode/uploaded/
        Alias /robots.txt /var/www/geonode/geonode/static_root/robots.txt

        <Proxy *>
            #Order allow,deny
            #Allow from all
            Require all granted
        </Proxy>

        ProxyPreserveHost On
        ProxyPass /geoserver http://localhost:8080/geoserver
        ProxyPassReverse /geoserver http://localhost:8080/geoserver

    </VirtualHost>
    ################################################################################

#### Enable geonode website on apache web server
    sudo a2ensite geonode
#### Set access permission for apache
    sudo chown www-data:www-data /var/www/geonode/geonode/static/
    sudo chown www-data:www-data /var/www/geonode/geonode/uploaded/
    sudo chown www-data:www-data /var/www/geonode/geonode/static_root/
#### Deploy geoserver webapp package to tomcat
    sudo cp /var/www/geonode/downloaded/geoserver.war /var/lib/tomcat7/webapps/
        # wait a moment, until war is extracted

##### Configure geonode auth integration for geoserver 
    sudo nano /var/lib/tomcat7/webapps/geoserver/WEB-INF/web.xml
        # add before closing </web-app> at end:
        <context-param>
            <param-name>GEONODE_BASE_URL</param-name>
            <param-value>http://192.168.1.206/</param-value>
        </context-param>
    sudo nano /var/lib/tomcat7/webapps/geoserver/data/security/auth/geonodeAuthProvider/config.xml
        # adjust baseurl
        <org.geonode.security.GeoNodeAuthProviderConfig>
          <id>-54fbcd7b:1402c24f6bc:-7fe9</id>
          <name>geonodeAuthProvider</name>
          <className>org.geonode.security.GeoNodeAuthenticationProvider</className>
          <baseUrl>http://192.168.1.206/</baseUrl>
        </org.geonode.security.GeoNodeAuthProviderConfig>

#### Create tomcat init script from sample
    sudo cp _configs/tomcat7/setenv.sh.sample /usr/share/tomcat7/bin/setenv.sh
    sudo nano /usr/share/tomcat7/bin/setenv.sh

    ################################################################################
    #!/bin/sh
    # adjust -Xmx based on server memory
    # export JAVA_OPTS="-Xms512m -Xmx4g -XX:MaxPermSize=270m -server -Djava.awt.headless=true -Djava.util.prefs.systemRoot=$CATALINA_HOME/content/thredds/javaUtilPrefs"
    export CATALINA_OPTS="$CATALINA_OPTS -Xms1g -Xmx1g -XX:MaxPermSize=256M -XX:CompileCommand=exclude,net/sf/saxon/event/ReceivingContentHandler.startEvent"
    ################################################################################

    sudo chmod +x /usr/share/tomcat7/bin/setenv.sh

#### Configure geoserver tomcat app
    sudo nano /etc/tomcat7/server.xml
         <Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           URIEncoding="UTF-8"
           redirectPort="8443"
           maxThreads="50" />
    sudo nano /var/lib/tomcat7/webapps/geoserver/data/printing/config.yaml
        # add to dnsmatch section
          - !dnsMatch
            host: 192.168.1.206
            port: 80
    sudo service apache2 restart
    sudo service tomcat7 restart

#### FIX GEOSERVER HTTP Status 404 Error #######################################
    # we need to replace openjre with oracle jre
    sudo apt-get purge openjdk\*
        y
    sudo add-apt-repository ppa:webupd8team/java
        Enter
    sudo apt-get update
    # download oracle jre installer @ 146MB
    sudo apt-get -y install oracle-java7-installer
        Accept the license
    sudo apt-get -y install tomcat7
    sudo nano /etc/default/tomcat7
        # add JAVA_HOME var
        JAVA_HOME=/usr/lib/jvm/java-7-oracle
    sudo service tomcat7 restart
################################################################################

#### Setup unoconv daemon service
    sudo apt-get -y install unoconv
    sudo cp _configs/unoconv/unoconvd.sample /etc/init.d/unoconvd
    sudo nano /etc/init.d/unoconvd

    ################################################################################
    #!/bin/sh
    ### BEGIN INIT INFO
    # Provides: unoconvd
    # Required-Start: $network
    # Required-Stop: $network
    # Default-Start: 2 3 5
    # Default-Stop:
    # Description: unoconvd - Converting documents to PDF by unoconv
    ### END INIT INFO
    case "$1" in
        start)
            /usr/bin/unoconv --listener &
            ;;
        stop)
            killall soffice.bin
            ;;
        restart)
            killall soffice.bin
            sleep 1
            /usr/bin/unoconv --listener &
            ;;
    esac
    ################################################################################

    sudo chmod 755 /etc/init.d/unoconvd
    sudo update-rc.d unoconvd defaults
    sudo service unoconvd start
    sudo service unoconvd stop
    sudo service unoconvd start
    # check for unoconv process
    ps aux | grep soffice.bin

#### Final steps
#### Open browser and go to geonode home @ http://192.168.1.206 login as admin user
#### Go to geonode geoserver web @ http://192.168.1.206/geoserver
    Global: Proxy Base URL: http://192.168.1.206/geoserver/
    JAI: disable tile recycling, enable JPEG Native Acceleration
#### Go to geonode django admin page @ http://192.168.1.206/admin/
    # change domain in /admin/sites/site/
        domain name: 192.168.1.206
        display name: GEONODE
#### DONE!!!

#### Optional: install phppgadmin
    sudo apt-get update
    sudo apt-get -y install phppgadmin
    sudo cp /etc/apache2/conf.d/phppgadmin /etc/apache2/conf.d/phppgadmin.orig
    sudo nano /etc/apache2/conf.d/phppgadmin
        # uncomment: allow from all
        order deny,allow
        deny from all
        allow from 127.0.0.0/255.0.0.0 ::1/128
        allow from all
    sudo ln -s /etc/apache2/conf.d/phppgadmin /etc/apache2/conf-enabled/phppgadmin.conf
    sudo service apache2 reload