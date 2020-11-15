* ip adress `37.205.14.245` 
* hostaname **zazvor**
```
ssh root@37.205.14.245
```
heslo a virtuální konzole:
https://vpsadmin.vpsfree.cz/ -> vps -> id 

### tiny-tiny-rss
v tuto chvílí běží [zde](http://37.205.14.245:8280/tt-rss/)

### homepage
https://ubuntu.com/tutorials/install-and-configure-apache#2-installing-apache

`/etc/httpd/conf.d/homepage.conf`

```
ManagedDomain brum.wiki www.brum.wiki

<VirtualHost *:443>
    ServerName www.brum.wiki
    ServerAlias brum.wiki
    Protocols h2 http/1.1

    SSLEngine on
</VirtualHost>
```
samotná stránka je na `/var/www/html/index.html`