# Занятия 22 и 23 23.09.2026 "Prometheus и zabbix"

Настройка мониторинга

## Цель:

научиться настраивать дашборд;

## Описание/Пошаговая инструкция выполнения домашнего задания:

## 🎯 Что нужно сделать?

Настроить дашборд с 4-мя графиками

- память;

- процессор;

- диск;

- сеть.

Настроить на одной из систем:

- zabbix (использовать screen (комплексный экран);

- prometheus - grafana.


## 🗂 Формат сдачи

Скриншот дашборда (в название дашборда - ваше имя).


# Решение

Лабораторная работа выполнялась на основе установки Zabbix server 8.0 LTS на Ubuntu Linux 22.04

### 1. Создание ВМ

Ниже приведён Vagrantfile для создания двух ВМ: server (на неё устанавливается и конфигурируется Zabbix server) и agent (на неё устанавливается Zabbix agent ля мониторинга).

```
[admin_insta11@mv334 zabbix_lab]$ cat Vagrantfile 
# -*- mode: ruby -*-
# vim: set ft=ruby :
BOX_NAME = ENV['VAGRANT_BOX'] || 'bento/ubuntu-22.04'


MACHINES = {
  :server => {
        :box_name => BOX_NAME,
        :ip_addr => '192.168.56.150'
  },
  :agent => {
        :box_name => BOX_NAME,
        :ip_addr => '192.168.56.151'
  }
}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|

      config.vm.define boxname do |box|

          box.vm.box = boxconfig[:box_name]
          box.vm.host_name = boxname.to_s

          box.vm.network "private_network", ip: boxconfig[:ip_addr]

          box.vm.provider :virtualbox do |vb|
            vb.customize ["modifyvm", :id, "--memory", "4096"]
          end

          box.vm.provision :shell do |s|
             s.inline = 'mkdir -p ~root/.ssh; cp ~vagrant/.ssh/auth* ~root/.ssh'
          end

      end
  end
end
```

После запуска Vagrant ВМ создаются:

```
[admin_insta11@mv334 zabbix_lab]$ VAGRANT_BOX=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'server' up with 'virtualbox' provider...
Bringing machine 'agent' up with 'virtualbox' provider...
==> server: Importing base box 'ubuntu-22.04-virtualbox'...
==> server: Matching MAC address for NAT networking...
==> server: Setting the name of the VM: zabbix_lab_server_1797844975749_97163
==> server: Clearing any previously set network interfaces...
==> server: Preparing network interfaces based on configuration...
    server: Adapter 1: nat
    server: Adapter 2: hostonly
==> server: Forwarding ports...
    server: 22 (guest) => 2222 (host) (adapter 1)
==> server: Running 'pre-boot' VM customizations...
==> server: Booting VM...
==> server: Waiting for machine to boot. This may take a few minutes...
    server: SSH address: 127.0.0.1:2222
    server: SSH username: vagrant
    server: SSH auth method: private key
    server: 
    server: Vagrant insecure key detected. Vagrant will automatically replace
    server: this with a newly generated keypair for better security.
    server: 
    server: Inserting generated public key within guest...
    server: Removing insecure key from the guest if it's present...
    server: Key inserted! Disconnecting and reconnecting using new SSH key...
==> server: Machine booted and ready!
==> server: Checking for guest additions in VM...
    server: The guest additions on this VM do not match the installed version of
    server: VirtualBox! In most cases this is fine, but in rare cases it can
    server: prevent things such as shared folders from working properly. If you see
    server: shared folder errors, please make sure the guest additions within the
    server: virtual machine match the version of VirtualBox you have installed on
    server: your host and reload your VM.
    server: 
    server: Guest Additions Version: 7.2.4
    server: VirtualBox Version: 7.1
==> server: Setting hostname...
==> server: Configuring and enabling network interfaces...
==> server: Mounting shared folders...
    server: /home/admin_insta11/zabbix_lab => /vagrant
==> server: Running provisioner: shell...
    server: Running: inline script
==> agent: Importing base box 'ubuntu-22.04-virtualbox'...
==> agent: Matching MAC address for NAT networking...
==> agent: Setting the name of the VM: zabbix_lab_agent_1797845071828_18368
==> agent: Fixed port collision for 22 => 2222. Now on port 2200.
==> agent: Clearing any previously set network interfaces...
==> agent: Preparing network interfaces based on configuration...
    agent: Adapter 1: nat
    agent: Adapter 2: hostonly
==> agent: Forwarding ports...
    agent: 22 (guest) => 2200 (host) (adapter 1)
==> agent: Running 'pre-boot' VM customizations...
==> agent: Booting VM...
==> agent: Waiting for machine to boot. This may take a few minutes...
    agent: SSH address: 127.0.0.1:2200
    agent: SSH username: vagrant
    agent: SSH auth method: private key
    agent: Warning: Connection reset. Retrying...
    agent: Warning: Remote connection disconnect. Retrying...
    agent: 
    agent: Vagrant insecure key detected. Vagrant will automatically replace
    agent: this with a newly generated keypair for better security.
    agent: 
    agent: Inserting generated public key within guest...
    agent: Removing insecure key from the guest if it's present...
    agent: Key inserted! Disconnecting and reconnecting using new SSH key...
==> agent: Machine booted and ready!
==> agent: Checking for guest additions in VM...
    agent: The guest additions on this VM do not match the installed version of
    agent: VirtualBox! In most cases this is fine, but in rare cases it can
    agent: prevent things such as shared folders from working properly. If you see
    agent: shared folder errors, please make sure the guest additions within the
    agent: virtual machine match the version of VirtualBox you have installed on
    agent: your host and reload your VM.
    agent: 
    agent: Guest Additions Version: 7.2.4
    agent: VirtualBox Version: 7.1
==> agent: Setting hostname...
==> agent: Configuring and enabling network interfaces...
==> agent: Mounting shared folders...
    agent: /home/admin_insta11/zabbix_lab => /vagrant
==> agent: Running provisioner: shell...
    agent: Running: inline script
[admin_insta11@mv334 zabbix_lab]$ 
[admin_insta11@mv334 zabbix_lab]$ 
[admin_insta11@mv334 zabbix_lab]$ vagrant status
Current machine states:

server                    running (virtualbox)
agent                     running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
[admin_insta11@mv334 zabbix_lab]$
```

2. Установка и конфигурирование необходимых пакетов на ВМ server


2.1 Устанавливаем БД MariaDB:

```
[admin_insta11@mv334 zabbix_lab]$ vagrant ssh server
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Mon Dec 21 09:26:05 AM UTC 2026

  System load:           0.11
  Usage of /:            15.3% of 30.34GB
  Memory usage:          5%
  Swap usage:            0%
  Processes:             166
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@server:~$ 
agrant@server:~$ sudo -i
root@server:~# 
root@server:~# sudo apt update
Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease
Get:2 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3,835 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [4,090 kB]
Get:7 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [535 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu jammy-updates/main Translation-en [598 kB]              
Get:9 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 Packages [6,800 kB]     
Get:10 http://us.archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 Packages [7,045 kB]   
Get:11 http://security.ubuntu.com/ubuntu jammy-security/restricted Translation-en [1,303 kB]                                       
Get:12 http://us.archive.ubuntu.com/ubuntu jammy-updates/restricted Translation-en [1,349 kB]                                      
Get:13 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 Packages [1,100 kB]                                         
Get:14 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages [1,330 kB]                                        
Get:15 http://security.ubuntu.com/ubuntu jammy-security/universe Translation-en [255 kB]                                           
Get:16 http://security.ubuntu.com/ubuntu jammy-security/multiverse amd64 Packages [88.5 kB]                                        
Get:17 http://security.ubuntu.com/ubuntu jammy-security/multiverse Translation-en [13.9 kB]                                        
Get:18 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe Translation-en [342 kB]                                          
Get:19 http://us.archive.ubuntu.com/ubuntu jammy-updates/multiverse amd64 Packages [86.3 kB]                                       
Get:20 http://us.archive.ubuntu.com/ubuntu jammy-updates/multiverse Translation-en [16.4 kB]                                       
Get:21 http://us.archive.ubuntu.com/ubuntu jammy-backports/main amd64 Packages [95.1 kB]                                           
Get:22 http://us.archive.ubuntu.com/ubuntu jammy-backports/main Translation-en [11.4 kB]                                           
Get:23 http://us.archive.ubuntu.com/ubuntu jammy-backports/universe amd64 Packages [33.6 kB]                                       
Get:24 http://us.archive.ubuntu.com/ubuntu jammy-backports/universe Translation-en [16.9 kB]                                       
Fetched 29.3 MB in 12s (2,478 kB/s)                                                                                                
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
225 packages can be upgraded. Run 'apt list --upgradable' to see them.

root@server:~#
root@server:~# sudo timedatectl set-timezone Asia/Irkutsk
root@server:~# 
root@server:~# date
Mon Dec 21 05:40:23 PM +08 2026
root@server:~#
oot@server:~# sudo apt install -y mariadb-server
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libfwupd2 libfwupdplugin5 libgcab-1.0-0 libgusb2 libmbim-glib4 libmbim-proxy libmm-glib0 libqmi-glib5 libqmi-proxy libsmbios-c2
  libtcl8.6 modemmanager tcl tcl8.6 usb-modeswitch usb-modeswitch-data
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  galera-4 libcgi-fast-perl libcgi-pm-perl libclone-perl libconfig-inifiles-perl libdbd-mysql-perl libdbi-perl
  libencode-locale-perl libfcgi-bin libfcgi-perl libfcgi0ldbl libhtml-parser-perl libhtml-tagset-perl libhtml-template-perl
  libhttp-date-perl libhttp-message-perl libio-html-perl liblwp-mediatypes-perl libmariadb3 libmysqlclient21 libsnappy1v5
  libtimedate-perl liburi-perl liburing2 mariadb-client-10.6 mariadb-client-core-10.6 mariadb-common mariadb-server-10.6
  mariadb-server-core-10.6 mysql-common socat
Suggested packages:
  libmldbm-perl libnet-daemon-perl libsql-statement-perl libdata-dump-perl libipc-sharedcache-perl libbusiness-isbn-perl
  libwww-perl mailx mariadb-test
The following NEW packages will be installed:
  galera-4 libcgi-fast-perl libcgi-pm-perl libclone-perl libconfig-inifiles-perl libdbd-mysql-perl libdbi-perl
  libencode-locale-perl libfcgi-bin libfcgi-perl libfcgi0ldbl libhtml-parser-perl libhtml-tagset-perl libhtml-template-perl
  libhttp-date-perl libhttp-message-perl libio-html-perl liblwp-mediatypes-perl libmariadb3 libmysqlclient21 libsnappy1v5
  libtimedate-perl liburi-perl liburing2 mariadb-client-10.6 mariadb-client-core-10.6 mariadb-common mariadb-server
  mariadb-server-10.6 mariadb-server-core-10.6 mysql-common socat
<...>
Restarting services...
 systemctl restart cron.service irqbalance.service multipathd.service udisks2.service vboxadd-service.service
Service restarts being deferred:
 /etc/needrestart/restart.d/dbus.service
 systemctl restart getty@tty1.service
 systemctl restart networkd-dispatcher.service
 systemctl restart systemd-logind.service
 systemctl restart user@1000.service

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@server:~# 
vagrant@server:~$ 
vagrant@server:~$ sudo systemctl enable --now mariadb
Synchronizing state of mariadb.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable mariadb
vagrant@server:~$ 
vagrant@server:~$ sudo systemctl status mariadb
● mariadb.service - MariaDB 10.6.23 database server
     Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2026-12-21 17:42:51 +08; 1min 11s ago
       Docs: man:mariadbd(8)
             https://mariadb.com/kb/en/library/systemd/
   Main PID: 855 (mariadbd)
     Status: "Taking your SQL requests now..."
      Tasks: 9 (limit: 30416)
     Memory: 93.6M
        CPU: 761ms
     CGroup: /system.slice/mariadb.service
             └─855 /usr/sbin/mariadbd

Dec 21 17:42:51 server mariadbd[855]: 2026-12-21 17:42:51 0 [Note] Server socket created on IP: '127.0.0.1'.
Dec 21 17:42:51 server mariadbd[855]: 2026-12-21 17:42:51 0 [Note] /usr/sbin/mariadbd: ready for connections.
Dec 21 17:42:51 server mariadbd[855]: Version: '10.6.23-MariaDB-0ubuntu0.22.04.1'  socket: '/run/mysqld/mysqld.sock'  port: 3306  U>
Dec 21 17:42:51 server systemd[1]: Started MariaDB 10.6.23 database server.
Dec 21 17:42:52 server /etc/mysql/debian-start[1581]: Looking for 'mariadb' as: /usr/bin/mariadb
Dec 21 17:42:52 server /etc/mysql/debian-start[1581]: Looking for 'mariadb-check' as: /usr/bin/mariadb-check
Dec 21 17:42:52 server /etc/mysql/debian-start[1581]: This installation of MariaDB is already upgraded to 10.6.23-MariaDB.
Dec 21 17:42:52 server /etc/mysql/debian-start[1581]: There is no need to run mysql_upgrade again.
Dec 21 17:42:52 server /etc/mysql/debian-start[1581]: You can use --force if you still want to run mysql_upgrade
Dec 21 17:42:52 server /etc/mysql/debian-start[1599]: Checking for insecure root accounts.
vagrant@server:~$ 
```

Установилась MariaDB версии 10.6

2.2 Устанавливаем необходимые пакеты Zabbix:

```
vagrant@server:~$ cd /tmp
vagrant@server:/tmp$ wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu22.04_all.deb
--2026-12-21 17:45:08--  https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu22.04_all.deb
Resolving repo.zabbix.com (repo.zabbix.com)... 178.128.6.101, 2604:a880:2:d0::2062:d001
Connecting to repo.zabbix.com (repo.zabbix.com)|178.128.6.101|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 8664 (8.5K) [application/octet-stream]
Saving to: ‘zabbix-release_latest_8.0+ubuntu22.04_all.deb’

zabbix-release_latest_8.0+ubuntu 100%[==========================================================>]   8.46K  --.-KB/s    in 0s      

2026-12-21 17:45:10 (91.0 MB/s) - ‘zabbix-release_latest_8.0+ubuntu22.04_all.deb’ saved [8664/8664]

vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo dpkg -i zabbix-release_latest_8.0+ubuntu22.04_all.deb
Selecting previously unselected package zabbix-release.
(Reading database ... 53939 files and directories currently installed.)
Preparing to unpack zabbix-release_latest_8.0+ubuntu22.04_all.deb ...
Unpacking zabbix-release (2:8.0-1+ubuntu22.04) ...
Setting up zabbix-release (2:8.0-1+ubuntu22.04) ...
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt update
Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                    
Hit:2 http://security.ubuntu.com/ubuntu jammy-security InRelease                             
Hit:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                            
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease    
Get:5 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease [2,462 B]
Get:6 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease [2,479 B]
Get:7 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease [3,920 B]
Get:8 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy/main Sources [1,554 B]
Get:9 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy/main all Packages [944 B]
Get:10 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy/main Sources [1,786 B]
Get:11 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy/main all Packages [1,082 B]
Get:12 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main Sources [3,287 B]
Get:13 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main amd64 Packages [5,390 B]
Get:14 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main all Packages [1,410 B]
Fetched 24.3 kB in 3s (9,624 B/s)      
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
All packages are up to date.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libfwupd2 libfwupdplugin5 libgcab-1.0-0 libgusb2 libmbim-glib4 libmbim-proxy libmm-glib0 libqmi-glib5 libqmi-proxy libsmbios-c2
  libtcl8.6 modemmanager tcl tcl8.6 usb-modeswitch usb-modeswitch-data
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  apache2 apache2-bin apache2-data apache2-utils fontconfig-config fonts-dejavu fonts-dejavu-core fonts-dejavu-extra fping
  libapache2-mod-php libapache2-mod-php8.1 libapr1 libaprutil1 libaprutil1-dbd-sqlite3 libaprutil1-ldap libc-ares2 libdeflate0
  libevent-extra-2.1-7 libevent-pthreads-2.1-7 libfontconfig1 libgd3 libjbig0 libjpeg-turbo8 libjpeg8 libltdl7 liblua5.3-0
  libmodbus5 libodbc2 libopenipmi0 libsensors-config libsensors5 libsnmp-base libsnmp40 libtiff5 libwebp7 libx11-6 libx11-data
  libxau6 libxcb1 libxdmcp6 libxpm4 mailcap mime-support php-bcmath php-common php-curl php-gd php-ldap php-mbstring php-mysql
  php-xml php8.1-bcmath php8.1-cli php8.1-common php8.1-curl php8.1-gd php8.1-ldap php8.1-mbstring php8.1-mysql php8.1-opcache
  php8.1-readline php8.1-xml snmpd ssl-cert
Suggested packages:
  apache2-doc apache2-suexec-pristine | apache2-suexec-custom www-browser php-pear libgd-tools odbc-postgresql tdsodbc lm-sensors
  snmp-mibs-downloader snmptrapd zabbix-nginx-conf
The following NEW packages will be installed:
  apache2 apache2-bin apache2-data apache2-utils fontconfig-config fonts-dejavu fonts-dejavu-core fonts-dejavu-extra fping
  libapache2-mod-php libapache2-mod-php8.1 libapr1 libaprutil1 libaprutil1-dbd-sqlite3 libaprutil1-ldap libc-ares2 libdeflate0
  libevent-extra-2.1-7 libevent-pthreads-2.1-7 libfontconfig1 libgd3 libjbig0 libjpeg-turbo8 libjpeg8 libltdl7 liblua5.3-0
  libmodbus5 libodbc2 libopenipmi0 libsensors-config libsensors5 libsnmp-base libsnmp40 libtiff5 libwebp7 libx11-6 libx11-data
  libxau6 libxcb1 libxdmcp6 libxpm4 mailcap mime-support php-bcmath php-common php-curl php-gd php-ldap php-mbstring php-mysql
  php-xml php8.1-bcmath php8.1-cli php8.1-common php8.1-curl php8.1-gd php8.1-ldap php8.1-mbstring php8.1-mysql php8.1-opcache
  php8.1-readline php8.1-xml snmpd ssl-cert zabbix-agent zabbix-apache-conf zabbix-frontend-php zabbix-server-mysql
  zabbix-sql-scripts
0 upgraded, 69 newly installed, 0 to remove and 0 not upgraded.
Need to get 53.9 MB of archives.
After this operation, 191 MB of additional disk space will be used.
<...>

No VM guests are running outdated hypervisor (qemu) binaries on this host.
vagrant@server:/tmp$ 
```

Создаём и импортируем БД zabbix, создаём пользователя zabbix с необходимыми привилегиями:

```
vagrant@server:/tmp$ sudo mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 31
Server version: 10.6.23-MariaDB-0ubuntu0.22.04.1 Ubuntu 22.04

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> 
MariaDB [(none)]> CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
Query OK, 1 row affected (0.001 sec)

MariaDB [(none)]> CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'zabbix_lab_pass';
Query OK, 0 rows affected (0.043 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
Query OK, 0 rows affected (0.004 sec)

MariaDB [(none)]> SET GLOBAL log_bin_trust_function_creators = 1;
Query OK, 0 rows affected (0.001 sec)

MariaDB [(none)]> QUIT;
Bye
vagrant@server:/tmp$ 
vagrant@server:/tmp$ zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | sudo mysql --default-character-set=utf8mb4 -uzabbix -pzabbix_lab_pass zabbix
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo sed -i 's/^# DBPassword=/DBPassword=zabbix_lab_pass/' /etc/zabbix/zabbix_server.conf
vagrant@server:/tmp$ 
```

Но после установки всех пакетов zabbix сервер не стартует по причине: ему требуется MariaDB более новой версии, чем установившаяся из репозитория Ubuntu версия MariaDB 10.6:

```
vagrant@server:/tmp$ sudo systemctl restart zabbix-server zabbix-agent apache2
Job for zabbix-server.service failed because the service did not take the steps required by its unit configuration.
See "systemctl status zabbix-server.service" and "journalctl -xeu zabbix-server.service" for details.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo journalctl -xeu zabbix-server.service
░░ A start job for unit zabbix-server.service has finished with a failure.
░░ 
░░ The job identifier is 1931 and the job result is failed.
Dec 21 17:52:17 server systemd[1]: zabbix-server.service: Scheduled restart job, restart counter is at 3.
░░ Subject: Automatic restarting of a unit has been scheduled
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░ 
░░ Automatic restarting of the unit zabbix-server.service has been scheduled, as the result for
░░ the configured Restart= setting for the unit.
Dec 21 17:52:17 server systemd[1]: Stopped Zabbix Server.
░░ Subject: A stop job for unit zabbix-server.service has finished
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░ 
░░ A stop job for unit zabbix-server.service has finished.
░░ 
░░ The job identifier is 2019 and the job result is done.
Dec 21 17:52:17 server systemd[1]: Starting Zabbix Server...
░░ Subject: A start job for unit zabbix-server.service has begun execution
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░ 
░░ A start job for unit zabbix-server.service has begun execution.
░░ 
░░ The job identifier is 2019.
Dec 21 17:52:19 server systemd[1]: zabbix-server.service: Can't open PID file /run/zabbix/zabbix_server.pid (yet?) after start: Ope>
Dec 21 17:52:19 server systemd[1]: zabbix-server.service: Failed with result 'protocol'.
░░ Subject: Unit failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░ 
░░ The unit zabbix-server.service has entered the 'failed' state with result 'protocol'.
Dec 21 17:52:19 server systemd[1]: Failed to start Zabbix Server.
░░ Subject: A start job for unit zabbix-server.service has failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░ 
░░ A start job for unit zabbix-server.service has finished with a failure.
░░ 
░░ The job identifier is 2019 and the job result is failed.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo tail -n 50 /var/log/zabbix/zabbix_server.log
 14837:20261221:175306.136 TLS support:               YES
 14837:20261221:175306.136 ******************************
 14837:20261221:175306.136 using configuration file: /etc/zabbix/zabbix_server.conf
 14837:20261221:175306.156 ==================================================
 14837:20261221:175306.156 Unable to start Zabbix server due to unsupported MariaDB database version (10.6.23).
 14837:20261221:175306.156 Must be at least (10.11.0).
 14837:20261221:175306.156 Use of supported database version is highly recommended.
 14837:20261221:175306.156 Override by setting AllowUnsupportedDBVersions=1 in Zabbix server configuration file at your own risk.
 14837:20261221:175306.156 ==================================================
 14837:20261221:175306.158 Zabbix Server stopped. Zabbix 8.0.0 (revision c81e276e505).
 14840:20261221:175318.386 Starting Zabbix Server. Zabbix 8.0.0 (revision c81e276e505).
 14840:20261221:175318.386 ****** Enabled features ******
 14840:20261221:175318.386 SNMP monitoring:           YES
 14840:20261221:175318.386 IPMI monitoring:           YES
 14840:20261221:175318.386 Web monitoring:            YES
 14840:20261221:175318.386 VMware monitoring:         YES
 14840:20261221:175318.386 SMTP authentication:       YES
 14840:20261221:175318.386 ODBC:                      YES
 14840:20261221:175318.386 SSH support:               YES
 14840:20261221:175318.386 IPv6 support:              YES
 14840:20261221:175318.386 TLS support:               YES
 14840:20261221:175318.386 ******************************
 14840:20261221:175318.386 using configuration file: /etc/zabbix/zabbix_server.conf
 14840:20261221:175318.400 ==================================================
 14840:20261221:175318.400 Unable to start Zabbix server due to unsupported MariaDB database version (10.6.23).
 14840:20261221:175318.400 Must be at least (10.11.0).
 14840:20261221:175318.400 Use of supported database version is highly recommended.
 14840:20261221:175318.400 Override by setting AllowUnsupportedDBVersions=1 in Zabbix server configuration file at your own risk.
 14840:20261221:175318.400 ==================================================
 14840:20261221:175318.403 Zabbix Server stopped. Zabbix 8.0.0 (revision c81e276e505).
 14843:20261221:175330.637 Starting Zabbix Server. Zabbix 8.0.0 (revision c81e276e505).
 14843:20261221:175330.637 ****** Enabled features ******
 14843:20261221:175330.637 SNMP monitoring:           YES
 14843:20261221:175330.637 IPMI monitoring:           YES
 14843:20261221:175330.637 Web monitoring:            YES
 14843:20261221:175330.637 VMware monitoring:         YES
 14843:20261221:175330.637 SMTP authentication:       YES
 14843:20261221:175330.637 ODBC:                      YES
 14843:20261221:175330.637 SSH support:               YES
 14843:20261221:175330.637 IPv6 support:              YES
 14843:20261221:175330.637 TLS support:               YES
 14843:20261221:175330.637 ******************************
 14843:20261221:175330.637 using configuration file: /etc/zabbix/zabbix_server.conf
 14843:20261221:175330.651 ==================================================
 14843:20261221:175330.651 Unable to start Zabbix server due to unsupported MariaDB database version (10.6.23).
 14843:20261221:175330.651 Must be at least (10.11.0).
 14843:20261221:175330.651 Use of supported database version is highly recommended.
 14843:20261221:175330.651 Override by setting AllowUnsupportedDBVersions=1 in Zabbix server configuration file at your own risk.
 14843:20261221:175330.651 ==================================================
 14843:20261221:175330.653 Zabbix Server stopped. Zabbix 8.0.0 (revision c81e276e505).
vagrant@server:/tmp$ 
```

Поэтому устанавливаем MariaDB версии 11.4 из репозитория MariaDB, для этого устанавливаем ключи и добавляем репозиторий:

```
vagrant@server:/tmp$ sudo apt-get install -y apt-transport-https curl
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
curl is already the newest version (7.81.0-1ubuntu1.32).
The following packages were automatically installed and are no longer required:
  libfwupd2 libfwupdplugin5 libgcab-1.0-0 libgusb2 libmbim-glib4 libmbim-proxy libmm-glib0 libqmi-glib5 libqmi-proxy libsmbios-c2
  libtcl8.6 modemmanager tcl tcl8.6 usb-modeswitch usb-modeswitch-data
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  apt-transport-https
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 163 kB of archives.
After this operation, 170 kB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 apt-transport-https all 2.4.15ubuntu0.1 [163 kB]
Fetched 163 kB in 1s (152 kB/s)             
Selecting previously unselected package apt-transport-https.
(Reading database ... 58429 files and directories currently installed.)
Preparing to unpack .../apt-transport-https_2.4.15ubuntu0.1_all.deb ...
Unpacking apt-transport-https (2.4.15ubuntu0.1) ...
Setting up apt-transport-https (2.4.15ubuntu0.1) ...
<...>
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo mkdir -p /etc/apt/keyrings
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo curl -o /etc/apt/keyrings/mariadb-keyring.pgp 'https://mariadb.org/api/mariadb-keyring.pgp'
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  103k    0  103k    0     0  87716      0 --:--:--  0:00:01 --:--:-- 87773
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo tee /etc/apt/sources.list.d/mariadb.sources > /dev/null <<EOF
X-Repolib-Name: MariaDB
Types: deb
URIs: https://deb.mariadb.org/11.4/ubuntu
Suites: jammy
Components: main main/debug
Signed-By: /etc/apt/keyrings/mariadb-keyring.pgp
EOF
vagrant@server:/tmp$ 
vagrant@server:/tmp$ curl -fsSL https://mariadb.org/mariadb_release_signing_key.pgp | sudo gpg --batch --yes --dearmor -o /etc/apt/keyrings/mariadb-keyring.gpg
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo chmod 644 /etc/apt/keyrings/mariadb-keyring.gpg
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo sed -i 's|/etc/apt/keyrings/mariadb-keyring.pgp|/etc/apt/keyrings/mariadb-keyring.gpg|' /etc/apt/sources.list.d/mariadb.sources
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo rm /etc/apt/keyrings/mariadb-keyring.pgp
vagrant@server:/tmp$ 
vagrant@server:/tmp$ gpg --show-keys /etc/apt/keyrings/mariadb-keyring.gpg | grep C74CD1D8
gpg: directory '/home/vagrant/.gnupg' created
gpg: keybox '/home/vagrant/.gnupg/pubring.kbx' created
      177F4010FE56CA3336300305F1656F24C74CD1D8
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt update
Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                                                          
Hit:3 http://security.ubuntu.com/ubuntu jammy-security InRelease                                                                   
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                            
Hit:5 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease                                                       
Hit:6 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease                                                    
Hit:7 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease                          
Hit:8 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease                            
Ign:2 https://distrohub.kyiv.ua/mariadb/mariadb-11.4.14/repo/ubuntu jammy InRelease               
Ign:2 https://distrohub.kyiv.ua/mariadb/mariadb-11.4.14/repo/ubuntu jammy InRelease
Ign:2 https://distrohub.kyiv.ua/mariadb/mariadb-11.4.14/repo/ubuntu jammy InRelease
Err:2 https://distrohub.kyiv.ua/mariadb/mariadb-11.4.14/repo/ubuntu jammy InRelease
  Could not connect to distrohub.kyiv.ua:443 (2a01:d0:fa02:5555:6829:17ff:fe25:da0c). - connect (101: Network is unreachable) Could not connect to distrohub.kyiv.ua:443 (94.232.212.163), connection timed out
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
All packages are up to date.
W: Failed to fetch https://deb.mariadb.org/11.4/ubuntu/dists/jammy/InRelease  Could not connect to distrohub.kyiv.ua:443 (2a01:d0:fa02:5555:6829:17ff:fe25:da0c). - connect (101: Network is unreachable) Could not connect to distrohub.kyiv.ua:443 (94.232.212.163), connection timed out
W: Some index files failed to download. They have been ignored, or old ones used instead.
vagrant@server:/tmp$ 
```

Автоматически выбранный киевский репозиторий недоступен - указываем адрес репозитория явно:

```
vagrant@server:/tmp$ sudo sed -i 's|https://deb.mariadb.org/11.4/ubuntu|https://archive.mariadb.org/mariadb-11.4.14/repo/ubuntu|' /etc/apt/sources.list.d/mariadb.sources
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo cat etc/apt/sources.list.d/mariadb.sources
cat: etc/apt/sources.list.d/mariadb.sources: No such file or directory
vagrant@server:/tmp$ sudo cat /etc/apt/sources.list.d/mariadb.sources
X-Repolib-Name: MariaDB
Types: deb
URIs: https://archive.mariadb.org/mariadb-11.4.14/repo/ubuntu
Suites: jammy
Components: main main/debug
Signed-By: /etc/apt/keyrings/mariadb-keyring.gpg
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt update
Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                                                          
Hit:2 http://security.ubuntu.com/ubuntu jammy-security InRelease                                                                   
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                                                           
Hit:5 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease    
Get:3 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy InRelease [27.9 kB]                
Hit:6 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease                             
Get:7 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 Packages [13.7 kB]
Get:8 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main/debug amd64 Packages [9,192 B]
Hit:9 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease
Hit:10 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease
Fetched 50.7 kB in 3s (18.6 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
6 packages can be upgraded. Run 'apt list --upgradable' to see them.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt install -y mariadb-server mariadb-client
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libfwupd2 libfwupdplugin5 libgcab-1.0-0 libgusb2 libmbim-glib4 libmbim-proxy libmm-glib0 libqmi-glib5 libqmi-proxy libsmbios-c2
  libsnappy1v5 libtcl8.6 modemmanager tcl tcl8.6 usb-modeswitch usb-modeswitch-data
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  mariadb-client-compat mariadb-client-core mariadb-common mariadb-server-compat mariadb-server-core pv stunnel4
Suggested packages:
  mariadb-test doc-base logcheck-database
The following packages will be REMOVED:
  mariadb-client-10.6 mariadb-client-core-10.6 mariadb-server-10.6 mariadb-server-core-10.6
The following NEW packages will be installed:
  mariadb-client-compat mariadb-client-core mariadb-server-compat mariadb-server-core pv stunnel4
The following packages will be upgraded:
  mariadb-client mariadb-common mariadb-server
3 upgraded, 6 newly installed, 4 to remove and 3 not upgraded.
Need to get 14.0 MB of archives.
After this operation, 38.7 MB disk space will be freed.
Get:1 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 stunnel4 amd64 3:5.63-1build1 [215 kB]
Get:6 https://archive.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-server-core amd64 1:11.4.14+maria~ubu2204 [7,479 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 pv amd64 1.6.6-1build2 [44.5 kB]                    
Get:2 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-common all 1:11.4.14+maria~ubu2204 [4,062 B]
Get:3 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-server amd64 1:11.4.14+maria~ubu2204 [3,344 kB]
Get:4 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-client amd64 1:11.4.14+maria~ubu2204 [1,864 kB]
Get:5 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-client-core amd64 1:11.4.14+maria~ubu2204 [1,067 kB]
Get:8 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-client-compat all 1:11.4.14+maria~ubu2204 [4,506 B]
Get:9 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy/main amd64 mariadb-server-compat all 1:11.4.14+maria~ubu2204 [3,356 B]
Fetched 14.0 MB in 12s (1,206 kB/s)                                                                                                
Preconfiguring packages ...
(Reading database ... 58437 files and directories currently installed.)
Preparing to unpack .../mariadb-common_1%3a11.4.14+maria~ubu2204_all.deb ...
Unpacking mariadb-common (1:11.4.14+maria~ubu2204) over (1:10.6.23-0ubuntu0.22.04.1) ...
dpkg: mariadb-server-10.6: dependency problems, but removing anyway as you requested:
 mariadb-server depends on mariadb-server-10.6 (>= 1:10.6.23-0ubuntu0.22.04.1).

(Reading database ... 58438 files and directories currently installed.)
Removing mariadb-server-10.6 (1:10.6.23-0ubuntu0.22.04.1) ...
Setting up mariadb-common (1:11.4.14+maria~ubu2204) ...
Installing new version of config file /etc/mysql/mariadb.cnf ...
(Reading database ... 58307 files and directories currently installed.)
Preparing to unpack .../mariadb-server_1%3a11.4.14+maria~ubu2204_amd64.deb ...
/var/lib/mysql: found previous version 10.6
Unpacking mariadb-server (1:11.4.14+maria~ubu2204) over (1:10.6.23-0ubuntu0.22.04.1) ...
<...>

No VM guests are running outdated hypervisor (qemu) binaries on this host.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ mysql -V
mysql: Deprecated program name. It will be removed in a future release, use '/usr/bin/mariadb' instead
mysql from 11.4.14-MariaDB, client 15.2 for debian-linux-gnu (x86_64) using  EditLine wrapper
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo systemctl restart mariadb
\vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo systemctl restart zabbix-server
vagrant@server:/tmp$ 
vagrant@server:/tmp$ systemctl status zabbix-server --no-pager
● zabbix-server.service - Zabbix Server
     Loaded: loaded (/lib/systemd/system/zabbix-server.service; disabled; vendor preset: enabled)
     Active: active (running) since Mon 2026-12-21 18:05:01 +08; 11s ago
    Process: 17397 ExecStart=/usr/sbin/zabbix_server -c $CONFFILE (code=exited, status=0/SUCCESS)
   Main PID: 17399 (zabbix_server)
      Tasks: 91 (limit: 4608)
     Memory: 60.1M
        CPU: 487ms
     CGroup: /system.slice/zabbix-server.service
             ├─17399 /usr/sbin/zabbix_server -c /etc/zabbix/zabbix_server.conf
             ├─17400 "/usr/sbin/zabbix_server: ha manager" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
             ├─17401 "/usr/sbin/zabbix_server: supervisor #1 running at runlevel 5"
             ├─17416 "/usr/sbin/zabbix_server: task manager [processed 0 task(s) in 0.000833 sec, idle 5 sec]"
             ├─17419 "/usr/sbin/zabbix_server: history syncer #1 [processed 0 values, 0+0 triggers in 0.000059 (0.000,0.000,0.000,0…
             ├─17420 "/usr/sbin/zabbix_server: history syncer #2 [processed 0 values, 0+0 triggers in 0.000045 (0.000,0.000,0.000,0…
             ├─17421 "/usr/sbin/zabbix_server: history syncer #3 [processed 0 values, 0+0 triggers in 0.000063 (0.000,0.000,0.000,0…
             ├─17423 "/usr/sbin/zabbix_server: history syncer #4 [processed 0 values, 0+0 triggers in 0.000059 (0.000,0.000,0.000,0…
             ├─17428 "/usr/sbin/zabbix_server: alert manager #1 [sent 0, failed 0 alerts, idle 5.072578 sec during 5.072915 sec]"
             ├─17429 "/usr/sbin/zabbix_server: alerter #1 started" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
             ├─17440 "/usr/sbin/zabbix_server: alerter #2 started" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
             ├─17447 "/usr/sbin/zabbix_server: alerter #3 started" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
             ├─17448 "/usr/sbin/zabbix_server: lld manager #1 [processed 1 LLD rules, idle 5.202281sec during 5.202675 sec]"
             ├─17449 "/usr/sbin/zabbix_server: lld worker #1 started" "" "" "" "" "" "" "" "" "" "" ""
             ├─17450 "/usr/sbin/zabbix_server: lld worker #2 started" "" "" "" "" "" "" "" "" "" "" ""
             ├─17451 "/usr/sbin/zabbix_server: housekeeper [startup idle for 30 minutes]"
             ├─17453 "/usr/sbin/zabbix_server: timer #1 [updated 0 hosts, suppressed 0 events in 0.001294 sec, idle 56 sec]"
             ├─17454 "/usr/sbin/zabbix_server: http poller #1 [got 0 values in 0.000099 sec, idle 5 sec]"
             ├─17456 "/usr/sbin/zabbix_server: browser poller #1 [got 0 values in 0.000135 sec, idle 5 sec]"
             ├─17458 "/usr/sbin/zabbix_server: discovery manager #1 [processing 0 rules, 0 unsaved checks]"
             ├─17459 "/usr/sbin/zabbix_server: escalator #1 [processed 0 escalations in 0.002515 sec, idle 3 sec]"
             ├─17460 "/usr/sbin/zabbix_server: proxy poller #1 [exchanged data with 0 proxies in 0.000188 sec, idle 5 sec]"
             ├─17461 "/usr/sbin/zabbix_server: self-monitoring [processed data in 0.000044 sec, idle 1 sec]"
             ├─17462 "/usr/sbin/zabbix_server: poller #1 [got 0 values in 0.000091 sec, idle 5 sec]"
             ├─17463 "/usr/sbin/zabbix_server: poller #2 [got 0 values in 0.000096 sec, idle 5 sec]"
             ├─17464 "/usr/sbin/zabbix_server: poller #3 [got 0 values in 0.000091 sec, idle 5 sec]"
             ├─17465 "/usr/sbin/zabbix_server: poller #4 [got 0 values in 0.000093 sec, idle 5 sec]"
             ├─17468 "/usr/sbin/zabbix_server: poller #5 [got 0 values in 0.000062 sec, idle 5 sec]"
             ├─17469 "/usr/sbin/zabbix_server: unreachable poller #1 [got 0 values in 0.000094 sec, idle 5 sec]"
             ├─17470 "/usr/sbin/zabbix_server: trapper #1 [processed data in 0.000000 sec, waiting for connection]"
             ├─17471 "/usr/sbin/zabbix_server: trapper #2 [processed data in 0.000000 sec, waiting for connection]"
             ├─17473 "/usr/sbin/zabbix_server: trapper #3 [processed data in 0.000000 sec, waiting for connection]"
             ├─17474 "/usr/sbin/zabbix_server: trapper #4 [processed data in 0.000000 sec, waiting for connection]"
             ├─17475 "/usr/sbin/zabbix_server: trapper #5 [processed data in 0.000000 sec, waiting for connection]"
             ├─17476 "/usr/sbin/zabbix_server: icmp pinger #1 [got 0 values in 0.000094 sec, idle 5 sec]"
             ├─17477 "/usr/sbin/zabbix_server: alert syncer [queued 0 alerts(s), flushed 0 result(s) in 0.000003 sec, idle 1 sec]"
             ├─17478 "/usr/sbin/zabbix_server: history poller #1 [got 0 values in 0.000082 sec, idle 5 sec]"
             ├─17479 "/usr/sbin/zabbix_server: history poller #2 [got 0 values in 0.000104 sec, idle 5 sec]"
             ├─17480 "/usr/sbin/zabbix_server: history poller #3 [got 0 values in 0.000409 sec, idle 5 sec]"
             ├─17481 "/usr/sbin/zabbix_server: history poller #4 [got 0 values in 0.000116 sec, idle 5 sec]"
             ├─17482 "/usr/sbin/zabbix_server: history poller #5 [got 0 values in 0.000089 sec, idle 5 sec]"
             ├─17483 "/usr/sbin/zabbix_server: availability manager #1 [queued 1, processed 0 values, idle 5.002868 sec during 5.00…
             ├─17484 "/usr/sbin/zabbix_server: trigger housekeeper [startup idle for 60 second(s)]"
             ├─17485 "/usr/sbin/zabbix_server: odbc poller #1 [got 0 values in 0.000098 sec, idle 5 sec]"
             ├─17486 "/usr/sbin/zabbix_server: http agent poller #1 [got 0 values, queued 0 in 5 sec, awaiting 0]"
             ├─17487 "/usr/sbin/zabbix_server: telemetry query poller #1 [got 0 values, queued 0 in 5 sec, awaiting 0]"
             ├─17488 "/usr/sbin/zabbix_server: agent poller #1 [got 5 values, queued 6 in 5 sec, awaiting 1]"
             ├─17489 "/usr/sbin/zabbix_server: snmp poller #1 [got 0 values, queued 0 in 5 sec, awaiting 0]"
             ├─17490 "/usr/sbin/zabbix_server: configuration syncer worker [synced 0, updated 0 item names in 0.004760 sec, idle]"
             ├─17491 "/usr/sbin/zabbix_server: internal poller #1 [got 0 values in 0.000037 sec, idle 5 sec]"
             └─17505 "/usr/sbin/zabbix_server: proxy group manager #1 started" "" ""

Dec 21 18:05:01 server systemd[1]: Starting Zabbix Server...
Dec 21 18:05:01 server systemd[1]: Started Zabbix Server.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo tail -n 20 /var/log/zabbix/zabbix_server.log
 17486:20261221:180503.260 thread started
 17488:20261221:180503.260 server #48 started [agent poller #1]
 17488:20261221:180503.261 thread started
 17483:20261221:180503.261 server #43 started [availability manager #1]
 17490:20261221:180503.261 server #50 started [configuration syncer worker #1]
 17484:20261221:180503.263 server #44 started [trigger housekeeper #1]
 17505:20261221:180503.264 server #52 started [proxy group manager #1]
 17485:20261221:180503.267 server #45 started [odbc poller #1]
 17469:20261221:180503.267 server #30 started [unreachable poller #1]
 17489:20261221:180503.268 server #49 started [snmp poller #1]
 17489:20261221:180503.274 thread started
 17458:20261221:180503.369 [discovery worker #1] thread started [discovery worker #1]
 17458:20261221:180503.369 [discovery worker #3] thread started [discovery worker #3]
 17458:20261221:180503.369 [discovery worker #2] thread started [discovery worker #2]
 17458:20261221:180503.370 [discovery worker #4] thread started [discovery worker #4]
 17458:20261221:180503.370 [discovery worker #5] thread started [discovery worker #5]
 17488:20261221:180505.268 enabling Zabbix agent checks on host "Zabbix server": interface became available
 17423:20261221:180528.333 item "Zabbix server:zabbix[connector_queue]" became not supported: connector is not initialized: please check "StartConnectors" configuration parameter
 17419:20261221:180529.342 item "Zabbix server:zabbix[process,connector manager,avg,busy]" became not supported: No "connector manager" processes started.
 17421:20261221:180530.349 item "Zabbix server:zabbix[process,connector worker,avg,busy]" became not supported: No "connector worker" processes started.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo systemctl enable zabbix-server zabbix-agent apache2
Synchronizing state of zabbix-server.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable zabbix-server
Synchronizing state of zabbix-agent.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable zabbix-agent
Synchronizing state of apache2.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable apache2
Created symlink /etc/systemd/system/multi-user.target.wants/zabbix-server.service → /lib/systemd/system/zabbix-server.service.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ 
vagrant@server:/tmp$ systemctl status ufw
● ufw.service - Uncomplicated firewall
     Loaded: loaded (/lib/systemd/system/ufw.service; enabled; vendor preset: enabled)
     Active: active (exited) since Mon 2026-12-21 17:42:29 +08; 24min ago
       Docs: man:ufw(8)
   Main PID: 605 (code=exited, status=0/SUCCESS)
        CPU: 3ms

Dec 21 17:42:29 server systemd[1]: Starting Uncomplicated firewall...
Dec 21 17:42:29 server systemd[1]: Finished Uncomplicated firewall.
vagrant@server:/tmp$ 
```

Открываем порты на firewall:

```
vagrant@server:/tmp$ sudo ufw allow 80/tcp
Rules updated
Rules updated (v6)
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo ufw allow 10051/tcp
Rules updated
Rules updated (v6)
vagrant@server:/tmp$
```

Проверяем подключение к БД zabbix с созданным пользователем:

```
vagrant@server:~$ mysql -uzabbix -pzabbix_lab_pass -h localhost zabbix -e "SELECT VERSION(); SHOW TABLES;" | head
mysql: Deprecated program name. It will be removed in a future release, use '/usr/bin/mariadb' instead
VERSION()
11.4.14-MariaDB-ubu2204
Tables_in_zabbix
acknowledges
actions
alerts
auditlog
autoreg_host
cep_condition
cep_operation
vagrant@server:~$
```

После обновления MariaDB до версии 11.4 Zabbix server 8.0 успешно запустился.

Однако при заходе на его WEB-интерфейс выдаётся ошибка: ‘Minimum required PHP version is 8.2.0.’ - требуется обновление версии PHP 8.1 до 8.2

Обновляем PHP до версии 8.2, отключаем модуль 8.1 и подключаем 8.2, перезагружаем apache2:

```
vagrant@server:/tmp$ sudo add-apt-repository -y ppa:ondrej/php
PPA publishes dbgsym, you may need to include 'main/debug' component
Repository: 'deb https://ppa.launchpadcontent.net/ondrej/php/ubuntu/ jammy main'
Description:
This PPA is frozen and no longer receives updates. The PHP packages for Ubuntu are now published at https://packages.sury.org/php/

MIGRATION (Ubuntu Jammy and Noble)

  sudo apt update
  sudo apt install debsuryorg-repository-php
  sudo add-apt-repository --remove ppa:ondrej/php
  sudo apt update

The debsuryorg-repository-php package enables the new repository. Nothing is removed or downgraded; the installed PHP packages stay as they are and get their next updates from the new repository.

NEW INSTALLATIONS (Ubuntu Jammy, Noble and Resolute)

Follow the instructions at https://packages.sury.org/php/README.txt
More info: https://launchpad.net/~ondrej/+archive/ubuntu/php
Adding repository.
Adding deb entry to /etc/apt/sources.list.d/ondrej-ubuntu-php-jammy.list
Adding disabled deb-src entry to /etc/apt/sources.list.d/ondrej-ubuntu-php-jammy.list
Adding key to /etc/apt/trusted.gpg.d/ondrej-ubuntu-php.gpg with fingerprint B8DC7E53946656EFBCE4C1DD71DAEAAB4AD4CAB6
Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                                                          
Hit:2 http://security.ubuntu.com/ubuntu jammy-security InRelease                                                                   
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                                                                  
Get:5 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy InRelease [24.6 kB]           
Hit:6 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease                                                                
Get:7 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy/main amd64 Packages [244 kB]              
Hit:3 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy InRelease                           
Get:8 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy/main Translation-en [47.9 kB]          
Hit:9 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease                 
Hit:10 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease                                                          
Hit:11 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease                                                            
Fetched 316 kB in 8s (39.9 kB/s)                                                                                                   
Reading package lists... Done
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt update
Hit:1 http://security.ubuntu.com/ubuntu jammy-security InRelease
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                                                          
Hit:4 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy InRelease                                                           
Hit:5 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                            
Hit:6 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease                                                        
Hit:3 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy InRelease                                                
Hit:7 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease                             
Hit:8 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease
Hit:9 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
28 packages can be upgraded. Run 'apt list --upgradable' to see them.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt install debsuryorg-repository-php
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libfwupd2 libfwupdplugin5 libgcab-1.0-0 libgusb2 libmbim-glib4 libmbim-proxy libmm-glib0 libqmi-glib5 libqmi-proxy libsmbios-c2
  libsnappy1v5 libtcl8.6 modemmanager tcl tcl8.6 usb-modeswitch usb-modeswitch-data
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  debsuryorg-archive-keyring
The following NEW packages will be installed:
  debsuryorg-archive-keyring debsuryorg-repository-php
0 upgraded, 2 newly installed, 0 to remove and 28 not upgraded.
Need to get 12.2 kB of archives.
After this operation, 80.9 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy/main amd64 debsuryorg-archive-keyring all 2025.11.18+ubuntu22.04.1+deb.sury.org+1 [7,204 B]
Get:2 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy/main amd64 debsuryorg-repository-php all 2026.11.20+ubuntu22.04.1+deb.sury.org+1 [5,012 B]
Fetched 12.2 kB in 1s (14.6 kB/s)                     
Preconfiguring packages ...
Selecting previously unselected package debsuryorg-archive-keyring.
(Reading database ... 58507 files and directories currently installed.)
Preparing to unpack .../debsuryorg-archive-keyring_2025.11.18+ubuntu22.04.1+deb.sury.org+1_all.deb ...
Unpacking debsuryorg-archive-keyring (2025.11.18+ubuntu22.04.1+deb.sury.org+1) ...
Selecting previously unselected package debsuryorg-repository-php.
Preparing to unpack .../debsuryorg-repository-php_2026.11.20+ubuntu22.04.1+deb.sury.org+1_all.deb ...
Unpacking debsuryorg-repository-php (2026.11.20+ubuntu22.04.1+deb.sury.org+1) ...
Setting up debsuryorg-archive-keyring (2025.11.18+ubuntu22.04.1+deb.sury.org+1) ...
Setting up debsuryorg-repository-php (2026.11.20+ubuntu22.04.1+deb.sury.org+1) ...

Creating config file /etc/apt/sources.list.d/php.sources with new version

The PHP packages are now provided by https://packages.sury.org/php/ and the
Ubuntu PHP PPA is no longer needed.  When convenient, remove it with:

  add-apt-repository --remove ppa:ondrej/php

Scanning processes...                                                                                                               
Scanning linux images...                                                                                                            

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo add-apt-repository --remove ppa:ondrej/php
PPA publishes dbgsym, you may need to include 'main/debug' component
Repository: 'deb https://ppa.launchpadcontent.net/ondrej/php/ubuntu/ jammy main'
Description:
This PPA is frozen and no longer receives updates. The PHP packages for Ubuntu are now published at https://packages.sury.org/php/

MIGRATION (Ubuntu Jammy and Noble)

  sudo apt update
  sudo apt install debsuryorg-repository-php
  sudo add-apt-repository --remove ppa:ondrej/php
  sudo apt update

The debsuryorg-repository-php package enables the new repository. Nothing is removed or downgraded; the installed PHP packages stay as they are and get their next updates from the new repository.

NEW INSTALLATIONS (Ubuntu Jammy, Noble and Resolute)

Follow the instructions at https://packages.sury.org/php/README.txt
More info: https://launchpad.net/~ondrej/+archive/ubuntu/php
Removing repository.
Press [ENTER] to continue or Ctrl-c to cancel.
Disabling deb entry in /etc/apt/sources.list.d/ondrej-ubuntu-php-jammy.list
Removing disabled deb entry from /etc/apt/sources.list.d/ondrej-ubuntu-php-jammy.list
Removing disabled deb-src entry from /etc/apt/sources.list.d/ondrej-ubuntu-php-jammy.list
Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                                                          
Hit:2 http://security.ubuntu.com/ubuntu jammy-security InRelease                                                                   
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                                                                  
Get:5 https://packages.sury.org/php jammy InRelease [6,078 B]                                
Hit:6 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease                                                        
Hit:3 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy InRelease                                                
Get:7 https://packages.sury.org/php jammy/main amd64 Packages [305 kB]
Hit:8 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease
Hit:9 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease
Hit:10 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease
Fetched 311 kB in 2s (164 kB/s)
Reading package lists... Done
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt update
Hit:1 https://packages.sury.org/php jammy InRelease
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                                          
Hit:3 http://security.ubuntu.com/ubuntu jammy-security InRelease                                                   
Hit:5 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease                            
Hit:6 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease                                                        
Hit:4 https://hasky.mariadb.org/mariadb-11.4.14/repo/ubuntu jammy InRelease                                                
Hit:7 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease
Hit:8 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease
Hit:9 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
28 packages can be upgraded. Run 'apt list --upgradable' to see them.
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo apt install -y libapache2-mod-php8.2 php8.2-fpm php8.2-mysql php8.2-gd php8.2-curl php8.2-xml php8.2-mbstring php8.2-bcmath php8.2-ldap
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libfwupd2 libfwupdplugin5 libgcab-1.0-0 libgusb2 libmbim-glib4 libmbim-proxy libmm-glib0 libqmi-glib5 libqmi-proxy libsmbios-c2
  libsnappy1v5 libtcl8.6 modemmanager tcl tcl8.6 usb-modeswitch usb-modeswitch-data
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  libabsl20210324 libaom3 libavif13 libdav1d5 libde265-0 libgav1-0 libgd3 libgomp1 libheif1 libimagequant0 libpcre2-8-0
  libx265-199 libyuv0 php-common php8.2-cli php8.2-common php8.2-opcache php8.2-readline
Suggested packages:
  php-pear libgd-tools
The following NEW packages will be installed:
  libabsl20210324 libaom3 libapache2-mod-php8.2 libavif13 libdav1d5 libde265-0 libgav1-0 libgomp1 libheif1 libimagequant0
  libx265-199 libyuv0 php8.2-bcmath php8.2-cli php8.2-common php8.2-curl php8.2-fpm php8.2-gd php8.2-ldap php8.2-mbstring
  php8.2-mysql php8.2-opcache php8.2-readline php8.2-xml
The following packages will be upgraded:
  libgd3 libpcre2-8-0 php-common
3 upgraded, 24 newly installed, 0 to remove and 25 not upgraded.
Need to get 13.1 MB of archives.
After this operation, 58.1 MB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 libabsl20210324 amd64 0~20210324.2-2ubuntu0.3 [386 kB]
Get:2 https://packages.sury.org/php jammy/main amd64 libpcre2-8-0 amd64 10.49-1+debsuryorg22.04.1+1 [260 kB]
Get:3 https://packages.sury.org/php jammy/main amd64 php-common all 2:108+debsuryorg22.04.1+1 [18.3 kB]
Get:4 https://packages.sury.org/php jammy/main amd64 php8.2-common amd64 8.2.37-1+debsuryorg22.04.1+1 [747 kB]
Get:5 https://packages.sury.org/php jammy/main amd64 php8.2-opcache amd64 8.2.37-1+debsuryorg22.04.1+1 [372 kB]
Get:6 https://packages.sury.org/php jammy/main amd64 php8.2-readline amd64 8.2.37-1+debsuryorg22.04.1+1 [13.4 kB]
Get:7 https://packages.sury.org/php jammy/main amd64 php8.2-cli amd64 8.2.37-1+debsuryorg22.04.1+1 [1,905 kB]
Get:8 https://packages.sury.org/php jammy/main amd64 libapache2-mod-php8.2 amd64 8.2.37-1+debsuryorg22.04.1+1 [1,843 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 libaom3 amd64 3.3.0-1ubuntu0.1 [1,748 kB]
Get:10 https://packages.sury.org/php jammy/main amd64 libgd3 amd64 2.3.3-17+debsuryorg22.04.1+php+2 [149 kB]
Get:11 https://packages.sury.org/php jammy/main amd64 php8.2-bcmath amd64 8.2.37-1+debsuryorg22.04.1+1 [16.3 kB]
Get:12 https://packages.sury.org/php jammy/main amd64 php8.2-curl amd64 8.2.37-1+debsuryorg22.04.1+1 [40.4 kB]
Get:13 https://packages.sury.org/php jammy/main amd64 php8.2-fpm amd64 8.2.37-1+debsuryorg22.04.1+1 [1,922 kB]
Get:14 https://packages.sury.org/php jammy/main amd64 php8.2-gd amd64 8.2.37-1+debsuryorg22.04.1+1 [32.9 kB]
Get:15 https://packages.sury.org/php jammy/main amd64 php8.2-ldap amd64 8.2.37-1+debsuryorg22.04.1+1 [34.5 kB]
Get:16 https://packages.sury.org/php jammy/main amd64 php8.2-mbstring amd64 8.2.37-1+debsuryorg22.04.1+1 [537 kB]
Get:17 https://packages.sury.org/php jammy/main amd64 php8.2-mysql amd64 8.2.37-1+debsuryorg22.04.1+1 [132 kB]
Get:18 https://packages.sury.org/php jammy/main amd64 php8.2-xml amd64 8.2.37-1+debsuryorg22.04.1+1 [125 kB]
Get:19 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 libdav1d5 amd64 0.9.2-1ubuntu0.1 [463 kB]
Get:20 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 libgav1-0 amd64 0.17.0-1build1 [336 kB]
Get:21 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 libyuv0 amd64 0.0~git20220104.b91df1a-2 [154 kB]
Get:22 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 libavif13 amd64 0.9.3-3 [69.5 kB]
Get:23 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 libde265-0 amd64 1.0.8-1ubuntu0.3 [290 kB]
Get:24 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 libx265-199 amd64 3.5-2 [1,170 kB]
Get:25 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 libheif1 amd64 1.12.0-2build1 [196 kB]                             
Get:26 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 libgomp1 amd64 12.3.0-1ubuntu1~22.04.5 [127 kB]                
Get:27 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 libimagequant0 amd64 2.17.0-1 [34.6 kB]                                
Fetched 13.1 MB in 7s (2,003 kB/s)                                                                                                 
<...>
Setting up libimagequant0:amd64 (2.17.0-1) ...
Setting up libabsl20210324:amd64 (0~20210324.2-2ubuntu0.3) ...
Setting up libx265-199:amd64 (3.5-2) ...
Setting up libdav1d5:amd64 (0.9.2-1ubuntu0.1) ...
Setting up php8.2-cli (8.2.37-1+debsuryorg22.04.1+1) ...
update-alternatives: using /usr/bin/php8.2 to provide /usr/bin/php (php) in auto mode
update-alternatives: using /usr/bin/phar8.2 to provide /usr/bin/phar (phar) in auto mode
update-alternatives: using /usr/bin/phar.phar8.2 to provide /usr/bin/phar.phar (phar.phar) in auto mode

Creating config file /etc/php/8.2/cli/php.ini with new version
Setting up libde265-0:amd64 (1.0.8-1ubuntu0.3) ...
Setting up libyuv0:amd64 (0.0~git20220104.b91df1a-2) ...
Setting up libheif1:amd64 (1.12.0-2build1) ...
Setting up php8.2-fpm (8.2.37-1+debsuryorg22.04.1+1) ...

Creating config file /etc/php/8.2/fpm/php.ini with new version
NOTICE: Not enabling PHP 8.2 FPM by default.
NOTICE: To enable PHP 8.2 FPM in Apache2 do:
NOTICE: a2enmod proxy_fcgi setenvif
NOTICE: a2enconf php8.2-fpm
NOTICE: You are seeing this message because you have apache2 package installed.
Created symlink /etc/systemd/system/multi-user.target.wants/php8.2-fpm.service → /lib/systemd/system/php8.2-fpm.service.
Setting up libgav1-0:amd64 (0.17.0-1build1) ...
Setting up libapache2-mod-php8.2 (8.2.37-1+debsuryorg22.04.1+1) ...

Creating config file /etc/php/8.2/apache2/php.ini with new version
libapache2-mod-php8.2: php8.1 module already enabled, not enabling PHP 8.2
Setting up libavif13:amd64 (0.9.3-3) ...
Setting up libgd3:amd64 (2.3.3-17+debsuryorg22.04.1+php+2) ...
Setting up php8.2-gd (8.2.37-1+debsuryorg22.04.1+1) ...

Creating config file /etc/php/8.2/mods-available/gd.ini with new version
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for libc-bin (2.35-0ubuntu3.19) ...
Processing triggers for php8.2-cli (8.2.37-1+debsuryorg22.04.1+1) ...
Processing triggers for php8.2-fpm (8.2.37-1+debsuryorg22.04.1+1) ...
NOTICE: Not enabling PHP 8.2 FPM by default.
NOTICE: To enable PHP 8.2 FPM in Apache2 do:
NOTICE: a2enmod proxy_fcgi setenvif
NOTICE: a2enconf php8.2-fpm
NOTICE: You are seeing this message because you have apache2 package installed.
Processing triggers for libapache2-mod-php8.2 (8.2.37-1+debsuryorg22.04.1+1) ...
Scanning processes...                                                                                                               
Scanning candidates...                                                                                                              
Scanning linux images...                                                                                                            

Running kernel seems to be up-to-date.

Restarting services...
 /etc/needrestart/restart.d/systemd-manager
 systemctl restart cron.service fwupd.service mariadb.service multipathd.service packagekit.service polkit.service ssh.service systemd-journald.service systemd-networkd.service systemd-resolved.service systemd-udevd.service udisks2.service upower.service zabbix-agent.service zabbix-server.service



^CService restarts being deferred:
 systemctl restart ModemManager.service
 /etc/needrestart/restart.d/dbus.service
 systemctl restart networkd-dispatcher.service
 systemctl restart systemd-logind.service
 systemctl restart user@1000.service

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.

vagrant@server:/tmp$ sudo a2dismod php8.1
Module php8.1 disabled.
To activate the new configuration, you need to run:
  systemctl restart apache2
vagrant@server:/tmp$ sudo a2enmod php8.2
Considering dependency mpm_prefork for php8.2:
Considering conflict mpm_event for mpm_prefork:
Considering conflict mpm_worker for mpm_prefork:
Module mpm_prefork already enabled
Considering conflict php5 for php8.2:
Enabling module php8.2.
To activate the new configuration, you need to run:
  systemctl restart apache2
vagrant@server:/tmp$ 
vagrant@server:/tmp$ apache2ctl -M | grep php
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.2.1. Set the 'ServerName' directive globally to suppress this message
 php_module (shared)
vagrant@server:/tmp$ 
vagrant@server:/tmp$ sudo sed -i 's/^;date.timezone =.*/date.timezone = Asia\/Irkutsk/' /etc/php/8.2/apache2/php.ini
vagrant@server:/tmp$ sudo sed -i 's/^;max_input_vars = .*/max_input_vars = 10000/' /etc/php/8.2/apache2/php.ini
vagrant@server:/tmp$ 
vagrant@server:/tmp$ grep -E '^date.timezone|^max_input_vars' /etc/php/8.2/apache2/php.ini
max_input_vars = 10000
date.timezone = Asia/Irkutsk
vagrant@server:/tmp$
vagrant@server:/tmp$ sudo systemctl restart apache2
vagrant@server:/tmp$ 
```

3. Устанавливаем и конфигурируем zabbix agent на ВМ agent:

```
[admin_insta11@mv334 zabbix_lab]$ vagrant ssh agent
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Mon Dec 21 10:48:06 AM UTC 2026

  System load:           0.06
  Usage of /:            15.3% of 30.34GB
  Memory usage:          5%
  Swap usage:            0%
  Processes:             139
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@agent:~$ 
vagrant@agent:~$ wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_8.0-1+ubuntu22.04_all.deb
--2026-12-21 10:48:36--  https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_8.0-1+ubuntu22.04_all.deb
Resolving repo.zabbix.com (repo.zabbix.com)... 178.128.6.101, 2604:a880:2:d0::2062:d001
Connecting to repo.zabbix.com (repo.zabbix.com)|178.128.6.101|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 8664 (8.5K) [application/octet-stream]
Saving to: ‘zabbix-release_8.0-1+ubuntu22.04_all.deb’

zabbix-release_8.0-1+ubuntu22.04_all.deb        100%[=====================================================================================================>]   8.46K  --.-KB/s    in 0s      

2026-12-21 10:48:37 (19.2 MB/s) - ‘zabbix-release_8.0-1+ubuntu22.04_all.deb’ saved [8664/8664]

vagrant@agent:~$ 
vagrant@agent:~$ sudo dpkg -i zabbix-release_8.0-1+ubuntu22.04_all.deb
Selecting previously unselected package zabbix-release.
(Reading database ... 45823 files and directories currently installed.)
Preparing to unpack zabbix-release_8.0-1+ubuntu22.04_all.deb ...
Unpacking zabbix-release (2:8.0-1+ubuntu22.04) ...
Setting up zabbix-release (2:8.0-1+ubuntu22.04) ...
vagrant@agent:~$ 
vagrant@agent:~$ sudo apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease                                          
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]                             
Get:4 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3,835 kB]
Get:5 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy InRelease [2,462 B]         
Get:6 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]                
Get:7 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy InRelease [2,479 B]        
Get:8 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [4,090 kB]
Get:9 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy InRelease [3,920 B]            
Get:10 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy/main Sources [1,554 B]                   
Get:11 https://repo.zabbix.com/zabbix/8.0/release/ubuntu jammy/main all Packages [944 B]       
Get:12 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy/main Sources [1,786 B]         
Get:13 https://repo.zabbix.com/zabbix-tools/debian-ubuntu jammy/main all Packages [1,082 B]    
Get:14 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [535 kB]                                   
Get:15 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main Sources [3,287 B]                                 
Get:16 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 Packages [6,800 kB]                             
Get:17 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main amd64 Packages [5,390 B]                          
Get:18 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main all Packages [1,410 B]                                        
Get:19 http://us.archive.ubuntu.com/ubuntu jammy-updates/main Translation-en [598 kB]                                            
Get:20 http://us.archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 Packages [7,045 kB]          
Get:21 http://security.ubuntu.com/ubuntu jammy-security/restricted Translation-en [1,303 kB]      
Get:22 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 Packages [1,100 kB]                   
Get:23 http://security.ubuntu.com/ubuntu jammy-security/universe Translation-en [255 kB]           
Get:24 http://security.ubuntu.com/ubuntu jammy-security/multiverse amd64 Packages [88.5 kB]          
Get:25 http://security.ubuntu.com/ubuntu jammy-security/multiverse Translation-en [13.9 kB]      
Get:26 http://us.archive.ubuntu.com/ubuntu jammy-updates/restricted Translation-en [1,349 kB]                                                                                                
Get:27 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages [1,330 kB]                                                                                                  
Get:28 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe Translation-en [342 kB]                                                                                                    
Get:29 http://us.archive.ubuntu.com/ubuntu jammy-updates/multiverse amd64 Packages [86.3 kB]                                                                                                 
Get:30 http://us.archive.ubuntu.com/ubuntu jammy-updates/multiverse Translation-en [16.4 kB]                                                                                                 
Get:31 http://us.archive.ubuntu.com/ubuntu jammy-backports/main amd64 Packages [95.1 kB]                                                                                                     
Get:32 http://us.archive.ubuntu.com/ubuntu jammy-backports/main Translation-en [11.4 kB]                                                                                                     
Get:33 http://us.archive.ubuntu.com/ubuntu jammy-backports/universe amd64 Packages [33.6 kB]                                                                                                 
Get:34 http://us.archive.ubuntu.com/ubuntu jammy-backports/universe Translation-en [16.9 kB]                                                                                                 
Fetched 29.4 MB in 10s (2,916 kB/s)                                                                                                                                                          
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
225 packages can be upgraded. Run 'apt list --upgradable' to see them.
vagrant@agent:~$ 
vagrant@agent:~$ 
vagrant@agent:~$ sudo apt install -y zabbix-agent
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libmodbus5
The following NEW packages will be installed:
  libmodbus5 zabbix-agent
0 upgraded, 2 newly installed, 0 to remove and 225 not upgraded.
Need to get 341 kB of archives.
After this operation, 1,008 kB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 libmodbus5 amd64 3.1.6-2+deb11u1build0.22.04.1 [25.7 kB]
Get:2 https://repo.zabbix.com/zabbix/8.0/stable/ubuntu jammy/main amd64 zabbix-agent amd64 2:8.0.0-1+ubuntu22.04 [316 kB]
Fetched 341 kB in 3s (122 kB/s)                   
Selecting previously unselected package libmodbus5:amd64.
(Reading database ... 45832 files and directories currently installed.)
Preparing to unpack .../libmodbus5_3.1.6-2+deb11u1build0.22.04.1_amd64.deb ...
Unpacking libmodbus5:amd64 (3.1.6-2+deb11u1build0.22.04.1) ...
Selecting previously unselected package zabbix-agent.
Preparing to unpack .../zabbix-agent_2%3a8.0.0-1+ubuntu22.04_amd64.deb ...
Unpacking zabbix-agent (2:8.0.0-1+ubuntu22.04) ...
Setting up libmodbus5:amd64 (3.1.6-2+deb11u1build0.22.04.1) ...
Setting up zabbix-agent (2:8.0.0-1+ubuntu22.04) ...
Created symlink /etc/systemd/system/multi-user.target.wants/zabbix-agent.service → /lib/systemd/system/zabbix-agent.service.
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for libc-bin (2.35-0ubuntu3.11) ...
Scanning processes...                                                                                                                                                                         
Scanning linux images...                                                                                                                                                                      

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
vagrant@agent:~$ 
vagrant@agent:~$ 
vagrant@agent:~$ sudo nano /etc/zabbix/zabbix_agentd.conf
vagrant@agent:~$ 
vagrant@agent:~$ sudo nano /etc/zabbix/zabbix_agentd.conf
vagrant@agent:~$ 
vagrant@agent:~$ sudo systemctl enable --now zabbix-agent
Synchronizing state of zabbix-agent.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable zabbix-agent
vagrant@agent:~$ 
vagrant@agent:~$ systemctl status zabbix-agent --no-pager
● zabbix-agent.service - Zabbix Agent
     Loaded: loaded (/lib/systemd/system/zabbix-agent.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2026-12-21 10:49:36 UTC; 3min 56s ago
   Main PID: 2301 (zabbix_agentd)
      Tasks: 13 (limit: 4554)
     Memory: 11.9M
        CPU: 332ms
     CGroup: /system.slice/zabbix-agent.service
             ├─2301 /usr/sbin/zabbix_agentd -c /etc/zabbix/zabbix_agentd.conf
             ├─2302 "/usr/sbin/zabbix_agentd: collector [idle 1 sec]" "" "" "" "" "" "" "" "" "" ""
             ├─2303 "/usr/sbin/zabbix_agentd: listener #1 [waiting for connection]"
             ├─2304 "/usr/sbin/zabbix_agentd: listener #2 [waiting for connection]"
             ├─2305 "/usr/sbin/zabbix_agentd: listener #3 [waiting for connection]"
             ├─2306 "/usr/sbin/zabbix_agentd: listener #4 [waiting for connection]"
             ├─2307 "/usr/sbin/zabbix_agentd: listener #5 [waiting for connection]"
             ├─2308 "/usr/sbin/zabbix_agentd: listener #6 [waiting for connection]"
             ├─2309 "/usr/sbin/zabbix_agentd: listener #7 [waiting for connection]"
             ├─2310 "/usr/sbin/zabbix_agentd: listener #8 [waiting for connection]"
             ├─2311 "/usr/sbin/zabbix_agentd: listener #9 [waiting for connection]"
             ├─2312 "/usr/sbin/zabbix_agentd: listener #10 [waiting for connection]"
             └─2313 "/usr/sbin/zabbix_agentd: active checks #1 [idle 1 sec]" "" "" ""

Dec 21 10:49:36 agent systemd[1]: Starting Zabbix Agent...
Dec 21 10:49:36 agent systemd[1]: Started Zabbix Agent.
vagrant@agent:~$ 
vagrant@agent:~$ ss -tlnp | grep 10050
LISTEN 0      4096         0.0.0.0:10050      0.0.0.0:*          
LISTEN 0      4096            [::]:10050         [::]:*          
vagrant@agent:~$ 
vagrant@agent:~$ 
vagrant@agent:~$ cat /var/log/zabbix/zabbix_agentd.log
cat: /var/log/zabbix/zabbix_agentd.log: Permission denied
vagrant@agent:~$ sudo cat /var/log/zabbix/zabbix_agentd.log
  2301:20261221:104936.354 Starting Zabbix Agent [Zabbix server]. Zabbix 8.0.0 (revision c81e276e505).
  2301:20261221:104936.354 **** Enabled features ****
  2301:20261221:104936.354 IPv6 support:          YES
  2301:20261221:104936.354 TLS support:           YES
  2301:20261221:104936.354 **************************
  2301:20261221:104936.354 using configuration file: /etc/zabbix/zabbix_agentd.conf
  2301:20261221:104936.356 agent #0 started [main process]
  2303:20261221:104936.356 agent #2 started [listener #1]
  2307:20261221:104936.360 agent #6 started [listener #5]
  2308:20261221:104936.362 agent #7 started [listener #6]
  2306:20261221:104936.364 agent #5 started [listener #4]
  2309:20261221:104936.366 agent #8 started [listener #7]
  2311:20261221:104936.368 agent #10 started [listener #9]
  2310:20261221:104936.368 agent #9 started [listener #8]
  2305:20261221:104936.370 agent #4 started [listener #3]
  2304:20261221:104936.372 agent #3 started [listener #2]
  2312:20261221:104936.374 agent #11 started [listener #10]
  2313:20261221:104936.376 agent #12 started [active checks #1]
  2302:20261221:104936.378 agent #1 started [collector]
  2313:20261221:104936.378 Unable to connect to [127.0.0.1]:10051 [cannot connect to [[127.0.0.1]:10051]: connection error (POLLERR,POLLHUP)]
  2313:20261221:104936.379 Unable to send heartbeat message to [127.0.0.1]:10051 [cannot connect to [[127.0.0.1]:10051]: connection error (POLLERR,POLLHUP)]
  2313:20261221:104936.379 Unable to connect to [127.0.0.1]:10051 [cannot connect to [[127.0.0.1]:10051]: connection error (POLLERR,POLLHUP)]
  2313:20261221:104936.379 Active check configuration update started to fail
  2308:20261221:105556.780 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2308:20261221:105612.779 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2312:20261221:105628.777 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2312:20261221:105642.068 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2312:20261221:105643.779 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
vagrant@agent:~$ 
vagrant@agent:~$ 
vagrant@agent:~$ systemctl restart zabbix-agent
==== AUTHENTICATING FOR org.freedesktop.systemd1.manage-units ===
Authentication is required to restart 'zabbix-agent.service'.
Authenticating as: vagrant
Password: 
vagrant@agent:~$ sudo systemctl restart zabbix-agent
vagrant@agent:~$ 
vagrant@agent:~$ sudo cat /var/log/zabbix/zabbix_agentd.log
  2301:20261221:104936.354 Starting Zabbix Agent [Zabbix server]. Zabbix 8.0.0 (revision c81e276e505).
  2301:20261221:104936.354 **** Enabled features ****
  2301:20261221:104936.354 IPv6 support:          YES
  2301:20261221:104936.354 TLS support:           YES
  2301:20261221:104936.354 **************************
  2301:20261221:104936.354 using configuration file: /etc/zabbix/zabbix_agentd.conf
  2301:20261221:104936.356 agent #0 started [main process]
  2303:20261221:104936.356 agent #2 started [listener #1]
  2307:20261221:104936.360 agent #6 started [listener #5]
  2308:20261221:104936.362 agent #7 started [listener #6]
  2306:20261221:104936.364 agent #5 started [listener #4]
  2309:20261221:104936.366 agent #8 started [listener #7]
  2311:20261221:104936.368 agent #10 started [listener #9]
  2310:20261221:104936.368 agent #9 started [listener #8]
  2305:20261221:104936.370 agent #4 started [listener #3]
  2304:20261221:104936.372 agent #3 started [listener #2]
  2312:20261221:104936.374 agent #11 started [listener #10]
  2313:20261221:104936.376 agent #12 started [active checks #1]
  2302:20261221:104936.378 agent #1 started [collector]
  2313:20261221:104936.378 Unable to connect to [127.0.0.1]:10051 [cannot connect to [[127.0.0.1]:10051]: connection error (POLLERR,POLLHUP)]
  2313:20261221:104936.379 Unable to send heartbeat message to [127.0.0.1]:10051 [cannot connect to [[127.0.0.1]:10051]: connection error (POLLERR,POLLHUP)]
  2313:20261221:104936.379 Unable to connect to [127.0.0.1]:10051 [cannot connect to [[127.0.0.1]:10051]: connection error (POLLERR,POLLHUP)]
  2313:20261221:104936.379 Active check configuration update started to fail
  2308:20261221:105556.780 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2308:20261221:105612.779 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2312:20261221:105628.777 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2312:20261221:105642.068 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2312:20261221:105643.779 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2303:20261221:105744.781 failed to accept an incoming connection: connection from "192.168.56.150" rejected, allowed hosts: "127.0.0.1"
  2301:20261221:105806.372 Got signal [signal:15(SIGTERM),sender_pid:2491,sender_uid:114,reason:0]. Exiting ...
  2301:20261221:105806.483 Zabbix Agent stopped. Zabbix 8.0.0 (revision c81e276e505).
  2494:20261221:105806.502 Starting Zabbix Agent [Kosogorov_Zabbix_agent]. Zabbix 8.0.0 (revision c81e276e505).
  2494:20261221:105806.502 **** Enabled features ****
  2494:20261221:105806.502 IPv6 support:          YES
  2494:20261221:105806.502 TLS support:           YES
  2494:20261221:105806.502 **************************
  2494:20261221:105806.503 using configuration file: /etc/zabbix/zabbix_agentd.conf
  2494:20261221:105806.505 agent #0 started [main process]
  2495:20261221:105806.506 agent #1 started [collector]
  2497:20261221:105806.507 agent #3 started [listener #2]
  2501:20261221:105806.510 agent #7 started [listener #6]
  2498:20261221:105806.511 agent #4 started [listener #3]
  2502:20261221:105806.512 agent #8 started [listener #7]
  2496:20261221:105806.514 agent #2 started [listener #1]
  2503:20261221:105806.515 agent #9 started [listener #8]
  2500:20261221:105806.517 agent #6 started [listener #5]
  2499:20261221:105806.518 agent #5 started [listener #4]
  2504:20261221:105806.520 agent #10 started [listener #9]
  2505:20261221:105806.521 agent #11 started [listener #10]
  2506:20261221:105806.522 agent #12 started [active checks #1]
vagrant@agent:~$ sudo tail -f /var/log/zabbix/zabbix_agentd.log
  2501:20261221:105806.510 agent #7 started [listener #6]
  2498:20261221:105806.511 agent #4 started [listener #3]
  2502:20261221:105806.512 agent #8 started [listener #7]
  2496:20261221:105806.514 agent #2 started [listener #1]
  2503:20261221:105806.515 agent #9 started [listener #8]
  2500:20261221:105806.517 agent #6 started [listener #5]
  2499:20261221:105806.518 agent #5 started [listener #4]
  2504:20261221:105806.520 agent #10 started [listener #9]
  2505:20261221:105806.521 agent #11 started [listener #10]
  2506:20261221:105806.522 agent #12 started [active checks #1]
^C
vagrant@agent:~$ 
```

4. Конфигурируем два хоста в интерфейсе Zabbix server - один из них сам Zabbix server, второй - ВМ с установленным Zabbix agent:

<img width="1049" height="653" alt="изображение" src="https://github.com/user-attachments/assets/e50ec695-541f-4035-ae1e-d5094ece6e8a" />


Ниже видно, то сконфигурированные хосты стали доступны:

<img width="1563" height="1003" alt="изображение" src="https://github.com/user-attachments/assets/2ed13325-939e-4052-bbff-e5aabfa4d5b5" />

Также видно поступление данных при опросе на странице Monitoring -> Latest data:

<img width="1575" height="993" alt="изображение" src="https://github.com/user-attachments/assets/6c8083f0-e5e6-4920-b816-3e9a97e44f30" />

5. Создаём Dashboard и в нём четыре виджета с графиками, а также виджет Host navigator для переключения хостов - результат представлен ниже:

графики для хоста Kosogorov_Zabbix_agent с установленным Zabbix agent:

<img width="1567" height="993" alt="изображение" src="https://github.com/user-attachments/assets/ce6f77fa-a743-4988-8f7e-b89831e90861" />

графики для хоста Kosogorov_Zabbix_server с установленным Zabbix server:

<img width="1561" height="1001" alt="изображение" src="https://github.com/user-attachments/assets/5eaa0d11-c8f2-4651-9198-00265773b354" />

**Вывод:** установлен и сконфигурирован Zabbix server и Zabbix agent на двух ВМ: настроен мониторинг двух Zabbix агентов, установленных на ВМ server и agent, создан кастомный Dashboard с чётырьмя графиками для мониторинга параметров CPU utilization, Memory usage, Disk utilization и Network. Текущий хост для мониторинга выбирается с помощью виджета Host navigator.

