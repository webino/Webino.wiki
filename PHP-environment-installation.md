#### [[HOME]] / [[Workstation prerequisites]] / PHP environment installation

Setup LAMP development environment.

### Install Web Server

We'll build Apache from source.

```
echo 'Installing Apache Web Server...' && \
sudo -i && \
apt-get -y purge apache* && apt-get autoremove -y && rm /var/www/html -rf && \
cd ~/Downloads && \
wget http://tux.rainside.sk/apache//httpd/httpd-2.4.9.tar.gz -O httpd.tar.gz && tar xvf httpd.tar.gz && rm httpd.tar.gz && mv httpd-* httpd && \
wget http://tux.rainside.sk/apache//apr/apr-1.5.1.tar.gz -O apr.tar.gz && tar xvf apr.tar.gz && rm apr.tar.gz && mv apr-* apr && \
wget http://tux.rainside.sk/apache//apr/apr-util-1.5.3.tar.gz -O apr-util.tar.gz && tar xvf apr-util.tar.gz && rm apr-util.tar.gz && \
mv apr-util-* apr-util && mv apr httpd/srclib && mv apr-util httpd/srclib && \
cd httpd && ./configure --bindir=/usr/bin --sbindir=/usr/sbin --sysconfdir=/etc/apache2 \
--with-perl --with-ssl --enable-ssl --enable-rewrite --enable-suexec --enable-info --enable-socache-shmbc --disable-autoindex  && \
make && make install && \
echo 'Installing upstart daemon...' && \
echo 'start on runlevel [2345]
stop on runlevel [!2345]
expect daemon
script
    exec /usr/sbin/apachectl start
end script
pre-stop script
    exec /usr/sbin/apachectl stop
end script
' > /etc/init/apache2.conf && initctl reload-configuration && \
mkdir -p /var/www/public && chown www-data:www-data /var/www -R && \
apachectl start
```

### Configure Web Server

```
echo 'Configuring Web Server...' && \
apachectl stop && chsh -s /bin/bash www-data \
mkdir -p /etc/apache2/conf.d && mkdir -p /etc/apache2/common && mkdir -p /var/log/apache2 && \
rm /usr/local/apache2/cgi-bin/* && \
echo "Include /etc/apache2/mods-enabled.conf" >> /etc/apache2/httpd.conf && \
echo "Include /etc/apache2/webino.conf" >> /etc/apache2/httpd.conf && \
echo 'Installing enabled modules config...' && \
echo 'LoadModule deflate_module modules/mod_deflate.so
LoadModule rewrite_module modules/mod_rewrite.so
LoadModule suexec_module modules/mod_suexec.so
' > /etc/apache2/mods-enabled.conf && \
echo 'Installing vendor config...' && \
echo '# Webino, s. r. o.
ServerName webino.sk
ServerAdmin info@webino.sk
Header set X-Powered-By "Webino, s. r. o. (www.webino.sk)"
<DirectoryMatch "^/.*/\#system">
    RedirectMatch 404 .*
</DirectoryMatch>
Include /etc/apache2/conf.d/
IncludeOptional /srv/*/vhost.conf
' > /etc/apache2/webino.conf && \
echo 'Configure web server...' && \
echo '# Apache settings
User  www-data
Group www-data
AddType text/x-component .htc
ErrorLog /var/log/apache2/error.log
CustomLog /var/log/apache2/access.log combined
' > /etc/apache2/conf.d/custom.conf && \
apachectl start
```