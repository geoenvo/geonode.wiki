`last update 31 Aug 2015`

#### what to do when GeoNode Server IP/address is changed
#### need to reconfigure GeoNode settings
#### base server: Ubuntu Server 14.04.3

#### edit network configuration
    sudo nano /etc/network/interfaces
        # change: address, netmask, network, broadcast, gateway, dns-nameservers
        # example
        auto eth0
        #iface eth0 inet dhcp
        iface eth0 inet static
        address 192.168.0.207
        netmask 255.255.255.0
        network 192.168.0.0
        broadcast 192.168.0.255
        gateway 192.168.0.1
        dns-nameservers 8.8.8.8 8.8.4.4

#### restart the network interface
    sudo ifdown eth0 && sudo ifup eth0

#### verify eth0 network settings
    ifconfig
    ping <NETWORK GATEWAY>
    ping 8.8.8.8

#### edit GeoNode settings
    cd /var/www/my_geonode
    sudo nano my_geonode/local_settings.py
        # adjust SITEURL
        # adjust PUBLIC_LOCATION
        # adjust ALLOWED_HOSTS

#### edit Apache site config for GeoNode
    sudo nano /etc/apache2/sites-enabled/geonode.conf
        # adjust ServerName

#### edit web.xml config for GeoServer
    sudo nano /var/lib/tomcat7/webapps/geoserver/WEB-INF/web.xml
        # adjust GEONODE_BASE_URL

#### edit auth config file for GeoServer
    sudo nano /var/lib/tomcat7/webapps/geoserver/data/security/auth/geonodeAuthProvider/config.xml
        # adjust baseUrl

#### edit printing config file for GeoServer
    sudo nano /var/lib/tomcat7/webapps/geoserver/data/printing/config.yaml
        # adjust dnsMatch host entry

#### restart services
    sudo service apache2 restart
    sudo service tomcat7 restart

#### update existing layers in GeoNode so they point to the new server address
    cd /var/www/my_geonode
    python manage.py updatelayers
    python manage.py updatemaplayerip

#### open browser and go to GeoNode website @ http://<SERVER ADDRESS>, login as the superuser
    # go to GeoServer web admin @ http://<SERVER ADDRESS>/geoserver
        # adjust Global => Proxy Base URL
    # go to GeoNode web admin @ http://<SERVER ADDRESS>/admin/
        # adjust domain in /admin/sites/site/

#### finally reboot the server
    sudo reboot

#### DONE!!!
