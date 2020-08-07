# Install Guide

This guide makes a number of assumptions, if these don't apply to you then you will need to adjust the steps accordingly.

The assumptions are:
 - You are working with a fresh Ubuntu 16.04 install.
 - `eth0` gives us our internet connectivity and this is currently working
 - `eth1` is our dedicated netboot VLAN using an IP of `192.168.1.1/24`
 - This server will provide DHCP/DNS/PXE/Routing for the netboot vlan
 - You are logged into the server as the root user

## Pre-Requirements

Firstly we need to install a few pre-requirements:

```bash
add-apt-repository -y ppa:ondrej/php
apt-get update
apt-get -y install dnsmasq apache2 libapache2-mod-php7.4 git php7.4-sqlite3 composer tftpd-hpa pxelinux ipxe unzip syslinux-efi
```

## Setting up routing/firewalling.

PXE-Manager is not designed to be public-facing so we're going to lock it down.

Firstly, install `ipset` and `iptables-persistent` to make firewall rule management easier.
```bash
apt-get install ipset iptables-persistent
```

We will allow the 192.168.0.0/24 network to access management and block everything else from eth0. We will also setup NAT from eth1.

If you have IPv6 enabled you will need to re-create appropriate INPUT rules there.

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward

ipset create TRUSTED hash:net
ipset add TRUSTED 192.168.0.0/24

/sbin/iptables -A INPUT -i eth0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
/sbin/iptables -A INPUT -i eth1 -j ACCEPT
/sbin/iptables -A INPUT -i eth0 -p tcp --dport 80 -m set --match-set TRUSTED src -j ACCEPT
/sbin/iptables -A INPUT -i eth0 -p tcp --dport 22 -m set --match-set TRUSTED src -j ACCEPT
/sbin/iptables -A INPUT -i eth0 -p tcp -j DROP
/sbin/iptables -A INPUT -i eth0 -p udp -j DROP
/sbin/iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
/sbin/iptables -A FORWARD -i eth0 -o eth1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
/sbin/iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT

/sbin/iptables-save > /etc/iptables/rules.v4
```

## Setting up TFTP and DNSMASQ

Now we can deploy the PXEBoot environment with DHCP using dnsmasq.

```bash
echo "" > /etc/dnsmasq.conf
echo "interface=eth1" >> /etc/dnsmasq.conf
echo "bind-interfaces" >> /etc/dnsmasq.conf
echo "dhcp-authoritative" >> /etc/dnsmasq.conf
echo "dhcp-range=192.168.1.50,192.168.1.150,15m" >> /etc/dnsmasq.conf
echo "dhcp-boot=pxelinux.0,192.168.1.1" >> /etc/dnsmasq.conf
service dnsmasq restart

cp /usr/lib/SYSLINUX.EFI/efi64/syslinux.efi /var/lib/tftpboot/syslinux.efi
cp /usr/lib/PXELINUX/pxelinux.0 /var/lib/tftpboot/pxelinux.0
cp /usr/lib/syslinux/modules/bios/ldlinux.c32 /var/lib/tftpboot/ldlinux.c32
cp /boot/ipxe.lkrn /var/lib/tftpboot/ipxe.lkrn
cp /boot/ipxe.efi /var/lib/tftpboot/ipxe.efi

mkdir /var/lib/tftpboot/pxelinux.cfg/
chown www-data: /var/lib/tftpboot/pxelinux.cfg/
```

## Setting up the webapp

Now the main app.

```bash
cd /var/www/
git clone https://github.com/shanemcc/pxe-manager
mkdir /var/www/pxe-manager/{data,templates_c}
touch /var/www/pxe-manager/config.local.php
chown -Rfv www-data: /var/www/pxe-manager

cd /var/www/pxe-manager
```

At this point, you should edit `/var/www/pxe-manager/config.local.php` and add any local config setting changes here that you require, you can look at `config.php` to see the defaults and documentation on what settings are available.

Now we can configure the webserver and init the app:
```bash
cd /var/www/pxe-manager
composer install
php /var/www/pxe-manager/admin/init.php
chown -Rfv www-data: /var/www/pxe-manager/data/db.sqlite

a2enmod rewrite
a2dissite 000-default

echo "" > /etc/apache2/sites-available/pxe-manager.conf
echo "<VirtualHost *:80>" >> /etc/apache2/sites-available/pxe-manager.conf
echo "  ServerName pxe-manager" >> /etc/apache2/sites-available/pxe-manager.conf
echo "  DocumentRoot /var/www/pxe-manager/public" >> /etc/apache2/sites-available/pxe-manager.conf
echo "  <Directory /var/www/pxe-manager/public>" >> /etc/apache2/sites-available/pxe-manager.conf
echo "   AllowOverride all" >> /etc/apache2/sites-available/pxe-manager.conf
echo "  </Directory>" >> /etc/apache2/sites-available/pxe-manager.conf
echo "</VirtualHost>" >> /etc/apache2/sites-available/pxe-manager.conf

a2ensite pxe-manager
service apache2 restart
```

## Done

You can now browse to `http://<serverip>` to begin configuring Images and Servers