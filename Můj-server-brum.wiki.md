* ip adress `37.205.14.245`
* playground `185.8.164.23`
* hostaname **zazvor**
```
ssh root@brum.wiki
```
heslo a virtuální konzole:
https://vpsadmin.vpsfree.cz/ -> vps -> id 

```
apt install git docker-compose
mkdir git && cd git
```

### tiny-tiny-rss
[návod](https://git.tt-rss.org/fox/ttrss-docker-compose/src/static-dockerhub/README.md)
v env jsem měnila:
* postgre password 
* SELF_URL_PATH IP
* HTTP_PORT=8280

TODO [spouštění přes systemd](https://community.hetzner.com/tutorials/docker-compose-as-systemd-service)

v tuto chvílí běží [zde](http://37.205.14.245:8280/tt-rss/)

### homepage
[apache+letsencrypt](https://www.root.cz/clanky/apache-pridava-podporu-let-s-encrypt-pro-https-staci-jeden-radek-konfigurace/)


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