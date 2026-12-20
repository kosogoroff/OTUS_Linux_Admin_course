# Занятие 14.12.2026 " 44 MySQL: Backup + Репликация"

Репликация mysql

## Цель:

Поработать с реаликацией MySQL.

## Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


###  Что нужно сделать?

В материалах приложены ссылки на вагрант для репликации и дамп базы bet.dmp

Базу развернуть на мастере и настроить так, чтобы реплицировались таблицы:

```
| bookmaker          |
| competition        |
| market             |
| odds               |
| outcome            |
```

Настроить GTID репликацию

варианты которые принимаются к сдаче

- рабочий вагрант файл
    
- скрины или логи SHOW TABLES

- конфиги*


пример в логе изменения строки и появления строки на реплике*

# Решение

### 1. Создание ВМ

Ниже приведён Vagrantfile для создания ВМ:

```
cat Vagrantfile 
# -*- mode: ruby -*-
# vim: set ft=ruby :
BOX_NAME = ENV['VAGRANT_BOX'] || 'centos/7'


MACHINES = {
  :master => {
        :box_name => BOX_NAME,
        :ip_addr => '192.168.56.150'
  },
  :slave => {
        :box_name => BOX_NAME,
        :ip_addr => '192.168.56.151'
  }
}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|

      config.vm.define boxname do |box|

          box.vm.box = boxconfig[:box_name]
          box.vm.host_name = boxname.to_s

          #box.vm.network "forwarded_port", guest: 3260, host: 3260+offset

          box.vm.network "private_network", ip: boxconfig[:ip_addr]

          box.vm.provider :virtualbox do |vb|
            vb.customize ["modifyvm", :id, "--memory", "2048"]
          end

          box.vm.provision :shell do |s|
             s.inline = 'mkdir -p ~root/.ssh; cp ~vagrant/.ssh/auth* ~root/.ssh'
          end

      end
  end
end
```

После запуска vagrant ВМ создаются:

```
[admin_insta11@mv334 stands-mysql]$ VAGRANT_BOX=almalinux9-stand-vb vagrant up
Bringing machine 'master' up with 'virtualbox' provider...
Bringing machine 'slave' up with 'virtualbox' provider...
==> master: Clearing any previously set network interfaces...
==> master: Preparing network interfaces based on configuration...
    master: Adapter 1: nat
    master: Adapter 2: hostonly
==> master: Forwarding ports...
    master: 22 (guest) => 2222 (host) (adapter 1)
==> master: Running 'pre-boot' VM customizations...
==> master: Booting VM...
==> master: Waiting for machine to boot. This may take a few minutes...
    master: SSH address: 127.0.0.1:2222
    master: SSH username: vagrant
    master: SSH auth method: private key
    master: Warning: Connection reset. Retrying...
    master: Warning: Connection reset. Retrying...
    master: Warning: Connection reset. Retrying...
    master: Warning: Connection reset. Retrying...
    master: Warning: Remote connection disconnect. Retrying...
    master: Warning: Connection reset. Retrying...
    master: Warning: Remote connection disconnect. Retrying...
    master: Warning: Connection reset. Retrying...
    master: 
    master: Vagrant insecure key detected. Vagrant will automatically replace
    master: this with a newly generated keypair for better security.
    master: 
    master: Inserting generated public key within guest...
    master: Removing insecure key from the guest if it's present...
    master: Key inserted! Disconnecting and reconnecting using new SSH key...
==> master: Machine booted and ready!
==> master: Checking for guest additions in VM...
    master: The guest additions on this VM do not match the installed version of
    master: VirtualBox! In most cases this is fine, but in rare cases it can
    master: prevent things such as shared folders from working properly. If you see
    master: shared folder errors, please make sure the guest additions within the
    master: virtual machine match the version of VirtualBox you have installed on
    master: your host and reload your VM.
    master: 
    master: Guest Additions Version: 7.2.16
    master: VirtualBox Version: 7.1
==> master: Setting hostname...
==> master: Configuring and enabling network interfaces...
==> master: Mounting shared folders...
    master: /home/admin_insta11/stands-mysql => /vagrant
==> master: Running provisioner: shell...
    master: Running: inline script
==> slave: Importing base box 'almalinux9-stand-vb'...
==> slave: Matching MAC address for NAT networking...
==> slave: Setting the name of the VM: stands-mysql_slave_1797680326011_53143
==> slave: Fixed port collision for 22 => 2222. Now on port 2200.
==> slave: Clearing any previously set network interfaces...
==> slave: Preparing network interfaces based on configuration...
    slave: Adapter 1: nat
    slave: Adapter 2: hostonly
==> slave: Forwarding ports...
    slave: 22 (guest) => 2200 (host) (adapter 1)
==> slave: Running 'pre-boot' VM customizations...
==> slave: Booting VM...
==> slave: Waiting for machine to boot. This may take a few minutes...
    slave: SSH address: 127.0.0.1:2200
    slave: SSH username: vagrant
    slave: SSH auth method: private key
    slave: Warning: Connection reset. Retrying...
    slave: Warning: Remote connection disconnect. Retrying...
    slave: Warning: Connection reset. Retrying...
    slave: Warning: Connection reset. Retrying...
    slave: Warning: Remote connection disconnect. Retrying...
    slave: Warning: Connection reset. Retrying...
    slave: Warning: Connection reset. Retrying...
    slave: Warning: Remote connection disconnect. Retrying...
    slave: Warning: Connection reset. Retrying...
    slave: 
    slave: Vagrant insecure key detected. Vagrant will automatically replace
    slave: this with a newly generated keypair for better security.
    slave: 
    slave: Inserting generated public key within guest...
    slave: Removing insecure key from the guest if it's present...
    slave: Key inserted! Disconnecting and reconnecting using new SSH key...
==> slave: Machine booted and ready!
==> slave: Checking for guest additions in VM...
    slave: The guest additions on this VM do not match the installed version of
    slave: VirtualBox! In most cases this is fine, but in rare cases it can
    slave: prevent things such as shared folders from working properly. If you see
    slave: shared folder errors, please make sure the guest additions within the
    slave: virtual machine match the version of VirtualBox you have installed on
    slave: your host and reload your VM.
    slave: 
    slave: Guest Additions Version: 7.2.16
    slave: VirtualBox Version: 7.1
==> slave: Setting hostname...
==> slave: Configuring and enabling network interfaces...
==> slave: Mounting shared folders...
    slave: /home/admin_insta11/stands-mysql => /vagrant
==> slave: Running provisioner: shell...
    slave: Running: inline script
[admin_insta11@mv334 stands-mysql]$ 
[admin_insta11@mv334 stands-mysql]$ 
[admin_insta11@mv334 stands-mysql]$ vagrant status
Current machine states:

master                    running (virtualbox)
slave                     running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
[admin_insta11@mv334 stands-mysql]$ 
[admin_insta11@mv334 stands-mysql]$ 
```

1. Устанавливаем Percona server на ВМ Master (на ВМ Slave устанавливается аналогично - не приводится)

```
[admin_insta11@mv334 stands-mysql]$ vagrant ssh master
[vagrant@master ~]$ 
[vagrant@master ~]$ sudo -i
[root@master ~]# 
[root@master ~]# dnf module list mysql
AlmaLinux 9 - AppStream                                                                             2.1 MB/s |  19 MB     00:09    
AlmaLinux 9 - BaseOS                                                                                1.7 MB/s |  21 MB     00:12    
AlmaLinux 9 - Extras                                                                                 12 kB/s |  33 kB     00:02    
AlmaLinux 9 - AppStream
Name                     Stream                    Profiles                                           Summary                       
mysql                    8.4                       api, client, filter, server [d]                    MySQL Module                  

Hint: [d]efault, [e]nabled, [x]disabled, [i]nstalled
[root@master ~]# 
[root@master ~]# dnf -y module disable mysql
Last metadata expiration check: 0:02:12 ago on Sat 19 Dec 2026 11:48:21 AM UTC.
Dependencies resolved.
====================================================================================================================================
 Package                        Architecture                  Version                          Repository                      Size
====================================================================================================================================
Disabling modules:
 mysql                                                                                                                             

Transaction Summary
====================================================================================================================================

Complete!
[root@master ~]# 
[root@master ~]# dnf install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
Last metadata expiration check: 0:02:39 ago on Sat 19 Dec 2026 11:48:21 AM UTC.
percona-release-latest.noarch.rpm                                                                    45 kB/s |  29 kB     00:00    
Dependencies resolved.
====================================================================================================================================
 Package                             Architecture               Version                      Repository                        Size
====================================================================================================================================
Installing:
 percona-release                     noarch                     1.0-34                       @commandline                      29 k

Transaction Summary
====================================================================================================================================
Install  1 Package

Total size: 29 k
Installed size: 54 k
Is this ok [y/N]: y
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                            1/1 
  Installing       : percona-release-1.0-34.noarch                                                                              1/1 
  Running scriptlet: percona-release-1.0-34.noarch                                                                              1/1 
* Enabling the Percona Release repository
<*> All done!
* Enabling the Percona Telemetry repository
<*> All done!
The percona-release package now contains a percona-release script that can enable additional repositories for our newer products.

Note: currently there are no repositories that contain Percona products or distributions enabled. We recommend you to enable Percona Distribution repositories instead of individual product repositories, because with the Distribution you will get not only the database itself but also a set of other componets that will help you work with your database.

For example, to enable the Percona Distribution for MySQL 8.0 repository use:

  percona-release setup pdps8.0

Note: To avoid conflicts with older product versions, the percona-release setup command may disable our original repository for some products.

For more information, please visit:
  https://docs.percona.com/percona-software-repositories/percona-release.html


  Verifying        : percona-release-1.0-34.noarch                                                                              1/1 

Installed:
  percona-release-1.0-34.noarch                                                                                                     

Complete!
[root@master ~]# 
[root@master ~]# percona-release enable-only ps-97-lts release
* Disabling all Percona Repositories
* Enabling the Percona Server for MySQL - PS 9.7- repository
<*> All done!
[root@master ~]# 
[root@master ~]# dnf install percona-server-server
Percona Release release/noarch YUM repository                                                       1.3 kB/s | 2.8 kB     00:02    
Percona Server for MySQL - PS 9.7- release/x86_64 YUM repository                                    362 kB/s | 1.7 MB     00:04    
Percona Telemetry release/x86_64 YUM repository                                                     3.1 kB/s | 6.1 kB     00:01    
Dependencies resolved.
====================================================================================================================================
 Package                                Architecture    Version                             Repository                         Size
====================================================================================================================================
Installing:
 percona-server-server                  x86_64          9.7.4-4.1.el9                       ps-97-lts-release-x86_64           72 M
Installing dependencies:
 libaio                                 x86_64          0.3.112-1.el9                       baseos                             23 k
 libatomic                              x86_64          11.5.0-17.el9_9.alma.1              baseos                             19 k
 net-tools                              x86_64          2.0-0.64.20160912git.el9            baseos                            294 k
 percona-icu-data-files                 x86_64          9.7.4-4.1.el9                       ps-97-lts-release-x86_64          2.3 M
 percona-server-client                  x86_64          9.7.4-4.1.el9                       ps-97-lts-release-x86_64          3.5 M
 percona-server-client-plugins          x86_64          9.7.4-4.1.el9                       ps-97-lts-release-x86_64          3.9 M
 percona-server-shared                  x86_64          9.7.4-4.1.el9                       ps-97-lts-release-x86_64          1.5 M
 percona-telemetry-agent                x86_64          1.0.22-1.el9                        telemetry-release-x86_64          5.1 M

Transaction Summary
====================================================================================================================================
Install  9 Packages

Total download size: 89 M
Installed size: 550 M
Is this ok [y/N]: y
Downloading Packages:
(1/9): libaio-0.3.112-1.el9.x86_64.rpm                                                               77 kB/s |  23 kB     00:00    
(2/9): libatomic-11.5.0-17.el9_9.alma.1.x86_64.rpm                                                   65 kB/s |  19 kB     00:00    
(3/9): net-tools-2.0-0.64.20160912git.el9.x86_64.rpm                                                596 kB/s | 294 kB     00:00    
(4/9): percona-icu-data-files-9.7.4-4.1.el9.x86_64.rpm                                              1.4 MB/s | 2.3 MB     00:01    
(5/9): percona-server-client-9.7.4-4.1.el9.x86_64.rpm                                               1.6 MB/s | 3.5 MB     00:02    
(6/9): percona-server-client-plugins-9.7.4-4.1.el9.x86_64.rpm                                       1.7 MB/s | 3.9 MB     00:02    
(7/9): percona-server-shared-9.7.4-4.1.el9.x86_64.rpm                                               1.6 MB/s | 1.5 MB     00:00    
(8/9): percona-telemetry-agent-1.0.22-1.el9.x86_64.rpm                                              2.3 MB/s | 5.1 MB     00:02    
(9/9): percona-server-server-9.7.4-4.1.el9.x86_64.rpm                                               3.0 MB/s |  72 MB     00:24    
------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                               3.3 MB/s |  89 MB     00:26     
Percona Server for MySQL - PS 9.7- release/x86_64 YUM repository                                    4.5 MB/s | 4.7 kB     00:00    
Importing GPG key 0x8507EFA5:
 Userid     : "Percona Development Team (Packaging key) <info@percona.com>"
 Fingerprint: 4D1B B29D 63D9 8E42 2B21 13B1 9334 A25F 8507 EFA5
 From       : /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY
Is this ok [y/N]: y
Key imported successfully
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Running scriptlet: percona-server-server-9.7.4-4.1.el9.x86_64                                                                 1/1 
  Preparing        :                                                                                                            1/1 
  Installing       : percona-server-shared-9.7.4-4.1.el9.x86_64                                                                 1/9 
  Running scriptlet: percona-server-shared-9.7.4-4.1.el9.x86_64                                                                 1/9 
  Running scriptlet: percona-telemetry-agent-1.0.22-1.el9.x86_64                                                                2/9 
  Installing       : percona-telemetry-agent-1.0.22-1.el9.x86_64                                                                2/9 
  Running scriptlet: percona-telemetry-agent-1.0.22-1.el9.x86_64                                                                2/9 
  Installing       : percona-server-client-plugins-9.7.4-4.1.el9.x86_64                                                         3/9 
  Running scriptlet: percona-server-client-plugins-9.7.4-4.1.el9.x86_64                                                         3/9 
  Installing       : percona-server-client-9.7.4-4.1.el9.x86_64                                                                 4/9 
  Installing       : percona-icu-data-files-9.7.4-4.1.el9.x86_64                                                                5/9 
  Installing       : net-tools-2.0-0.64.20160912git.el9.x86_64                                                                  6/9 
  Running scriptlet: net-tools-2.0-0.64.20160912git.el9.x86_64                                                                  6/9 
  Installing       : libatomic-11.5.0-17.el9_9.alma.1.x86_64                                                                    7/9 
  Installing       : libaio-0.3.112-1.el9.x86_64                                                                                8/9 
  Running scriptlet: percona-server-server-9.7.4-4.1.el9.x86_64                                                                 9/9 
  Installing       : percona-server-server-9.7.4-4.1.el9.x86_64                                                                 9/9 
  Running scriptlet: percona-server-server-9.7.4-4.1.el9.x86_64                                                                 9/9 
Percona Server is distributed with several useful UDF (User Defined Function) from Percona Toolkit.
Run the following command to install these functions (fnv_64, fnv1a_64, murmur_hash):
mysql -e "INSTALL COMPONENT 'file://component_percona_udf'"
See http://www.percona.com/doc/percona-server/9.0/management/udf_percona_toolkit.html for more details

  Running scriptlet: percona-telemetry-agent-1.0.22-1.el9.x86_64                                                                9/9 
percona-telemetry:x:1001:daemon

  Running scriptlet: percona-server-server-9.7.4-4.1.el9.x86_64                                                                 9/9 
  Verifying        : libaio-0.3.112-1.el9.x86_64                                                                                1/9 
  Verifying        : libatomic-11.5.0-17.el9_9.alma.1.x86_64                                                                    2/9 
  Verifying        : net-tools-2.0-0.64.20160912git.el9.x86_64                                                                  3/9 
  Verifying        : percona-icu-data-files-9.7.4-4.1.el9.x86_64                                                                4/9 
  Verifying        : percona-server-client-9.7.4-4.1.el9.x86_64                                                                 5/9 
  Verifying        : percona-server-client-plugins-9.7.4-4.1.el9.x86_64                                                         6/9 
  Verifying        : percona-server-server-9.7.4-4.1.el9.x86_64                                                                 7/9 
  Verifying        : percona-server-shared-9.7.4-4.1.el9.x86_64                                                                 8/9 
  Verifying        : percona-telemetry-agent-1.0.22-1.el9.x86_64                                                                9/9 

Installed:
  libaio-0.3.112-1.el9.x86_64                                   libatomic-11.5.0-17.el9_9.alma.1.x86_64                             
  net-tools-2.0-0.64.20160912git.el9.x86_64                     percona-icu-data-files-9.7.4-4.1.el9.x86_64                         
  percona-server-client-9.7.4-4.1.el9.x86_64                    percona-server-client-plugins-9.7.4-4.1.el9.x86_64                  
  percona-server-server-9.7.4-4.1.el9.x86_64                    percona-server-shared-9.7.4-4.1.el9.x86_64                          
  percona-telemetry-agent-1.0.22-1.el9.x86_64                  

Complete!
[root@master ~]# 
```

2. Конфигурируем и запускаем Percona server, загружаем в него базу данных

Копируем на сервер файлы конфигурации:

```
[root@master ~]# cp /vagrant/conf/conf.d/* /etc/my.cnf.d/
[root@master ~]# 
[root@master ~]# ll /etc/my.cnf.d/
total 20
-rw-r--r--. 1 root root 207 Dec 19 12:21 01-base.cnf
-rw-r--r--. 1 root root  48 Dec 19 12:21 02-max-connections.cnf
-rw-r--r--. 1 root root 487 Dec 19 12:21 03-performance.cnf
-rw-r--r--. 1 root root  66 Dec 19 12:21 04-slow-query.cnf
-rw-r--r--. 1 root root 385 Dec 19 12:21 05-binlog.cnf
[root@master ~]# 
```

**Примечание:** для корректного старта сервера пришлось закомментировать следующие параметры, являющиеся неправильными в современной версии Percona server:

```
/etc/my.cnf.d/03-performance.cnf:query-cache-limit = 64M
/etc/my.cnf.d/03-performance.cnf:query-cache-size = 1024M
/etc/my.cnf.d/05-binlog.cnf:expire-logs-days = 7
```

Также для подключения всех подготовленных конфигураций в директории /etc/my.cnf.d/ в конец файла /etc/my.cnf была добавлена директива

```
!includedir /etc/my.cnf.d/
```

После этого сервер успешно стартовал, в него загружена база данных bet, создан пользователь repl с правами для репликации. 
Затем снята копия базы данных bet с мастера за исключением таблиц bet.events_on_demand и bet.v_same_event , репликация которых не планируется:

```
[root@master ~]# systemctl restart mysql
[root@master ~]# 
[root@master ~]# systemctl status mysql
● mysqld.service - MySQL Server
     Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; preset: disabled)
     Active: active (running) since Sat 2026-12-19 12:38:13 UTC; 12s ago
       Docs: man:mysqld(8)
             http://dev.mysql.com/doc/refman/en/using-systemd.html
    Process: 21202 ExecStartPre=/usr/bin/mysqld_pre_systemd (code=exited, status=0/SUCCESS)
   Main PID: 21231 (mysqld)
     Status: "Server is operational"
      Tasks: 37 (limit: 5464)
     Memory: 586.2M (peak: 590.6M)
        CPU: 1.605s
     CGroup: /system.slice/mysqld.service
             └─21231 /usr/sbin/mysqld

Dec 19 12:38:08 master systemd[1]: Starting MySQL Server...
Dec 19 12:38:13 master systemd[1]: Started MySQL Server.
[root@master ~]# 
[root@master ~]# systemctl enable mysqld
[root@master ~]# 
[root@master ~]# 
[root@master ~]# systemctl status mysql
● mysqld.service - MySQL Server
     Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; preset: disabled)
     Active: active (running) since Sat 2026-12-19 12:38:13 UTC; 54s ago
       Docs: man:mysqld(8)
             http://dev.mysql.com/doc/refman/en/using-systemd.html
   Main PID: 21231 (mysqld)
     Status: "Server is operational"
      Tasks: 37 (limit: 5464)
     Memory: 589.1M (peak: 591.1M)
        CPU: 1.812s
     CGroup: /system.slice/mysqld.service
             └─21231 /usr/sbin/mysqld

Dec 19 12:38:08 master systemd[1]: Starting MySQL Server...
Dec 19 12:38:13 master systemd[1]: Started MySQL Server.
[root@master ~]# 
[root@master ~]# cat /var/log/mysqld.log | grep 'root@localhost:'
2026-12-19T12:23:00.433608Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: ;=BmylC7#dtP
[root@master ~]# 
[root@master ~]# mysql -uroot -p';=BmylC7#dtP'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 10
Server version: 9.7.4-4

Copyright (c) 2009-2026 Percona LLC and/or its affiliates
Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
mysql> ALTER USER USER() IDENTIFIED BY 'Otus#1234';
Query OK, 0 rows affected (0.094 sec)

mysql> exit
Bye
[root@master ~]#
[root@master ~]# mysql -uroot -p'Otus#1234'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 10
Server version: 9.7.4-4 Percona Server (GPL), Release 4, Revision 931a1775

Copyright (c) 2009-2026 Percona LLC and/or its affiliates
Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> SELECT @@server_id;
+-------------+
| @@server_id |
+-------------+
|           1 |
+-------------+
1 row in set (0.001 sec)

mysql> 
mysql> SHOW VARIABLES LIKE 'gtid_mode';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| gtid_mode     | ON    |
+---------------+-------+
1 row in set (0.080 sec)

mysql> 
mysql> show binary log status;
+---------------+----------+--------------+------------------+----------------------------------------+
| File          | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set                      |
+---------------+----------+--------------+------------------+----------------------------------------+
| binlog.000002 |      198 |              |                  | eba69611-fba6-11f1-bde4-080027d8a108:1 |
+---------------+----------+--------------+------------------+----------------------------------------+
1 row in set (0.001 sec)

mysql> 
mysql> CREATE DATABASE bet;
Query OK, 1 row affected (0.063 sec)

mysql> exit
Bye
[root@master ~]# mysql -uroot -p -D bet < /vagrant/bet.dmp
Enter password: 
[root@master ~]# 
[root@master ~]# mysql -uroot -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 12
Server version: 9.7.4-4 Percona Server (GPL), Release 4, Revision 931a1775

Copyright (c) 2009-2026 Percona LLC and/or its affiliates
Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> use bet;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> 
mysql> show tables;
+------------------+
| Tables_in_bet    |
+------------------+
| bookmaker        |
| competition      |
| events_on_demand |
| market           |
| odds             |
| outcome          |
| v_same_event     |
+------------------+
7 rows in set (0.004 sec)

mysql> 
mysql> CREATE USER 'repl'@'%' IDENTIFIED BY '!OtusLinux2018';
Query OK, 0 rows affected (0.094 sec)

mysql> SELECT user,host FROM mysql.user where user='repl';
+------+------+
| user | host |
+------+------+
| repl | %    |
+------+------+
1 row in set (0.002 sec)

mysql> 
mysql> GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
Query OK, 0 rows affected (0.011 sec)

mysql> GRANT REPLICATION CLIENT ON *.* TO 'repl'@'%';
Query OK, 0 rows affected (0.321 sec)

mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected, 1 warning (0.063 sec)

mysql> 

mysql> exit
Bye
[root@master ~]#
[root@master ~]# mysqldump --all-databases --triggers --routines --ignore-table=bet.events_on_demand --ignore-table=bet.v_same_event -uroot -p > master.sql
Enter password: 
Warning: A partial dump from a server that has GTIDs will by default include the GTIDs of all transactions, even those that changed suppressed parts of the database. If you don't want to restore GTIDs, pass --set-gtid-purged=OFF. To make a complete dump, pass --all-databases --triggers --routines --events. 
[root@master ~]# 
[root@master ~]# cp master.sql /vagrant/
[root@master ~]# 
```

**Примечание:** также пользователю repl дополнительно выдана привилегия REPLICATION CLIENT. 
Чтобы IO-поток реплики подключился и начал читать бинлог, нужен только REPLICATION SLAVE — он был с самого начала. Сама репликация бы заработала и без REPLICATION CLIENT:

```
[root@slave ~]# mysql -h 192.168.56.150 -P 3306 -u repl -p -e "SELECT NOW(); SHOW BINARY LOG STATUS;"
Enter password: 
+---------------------+
| NOW()               |
+---------------------+
| 2026-12-19 16:19:32 |
+---------------------+
ERROR 1227 (42000) at line 1: Access denied; you need (at least one of) the SUPER, REPLICATION CLIENT privilege(s) for this operation
[root@slave ~]# 
```

##### Зачем тогда привилегия REPLICATION CLIENT

Это привилегия для наблюдения, а не для транспорта: она разрешает команды типа SHOW BINARY LOG STATUS, SHOW BINARY LOGS, SHOW PRIVILEGES-класса для статуса бинлогов — то есть «клиентские» просмотры журналов. Плюс её требуют некоторые утилиты мониторинга (percona toolkit, mysqlbinlog в некоторых режимах) и команды просмотра статуса.

Рекомендация давать оба права — устоявшаяся практика: почти любая реальная эксплуатация реплики — это диагностика. Если понадобится SHOW REPLICA STATUS (его, кстати, разрешает как раз REPLICATION SLAVE), просмотр бинлогов при разборе расхождений, проверки утилитами бэкапов и мониторинга. Репликационный пользователь без REPLICATION CLIENT будет постоянно спотыкаться на административных командах — а дополнительный риск минимален: обе привилегии позволяют только читать журнал и подключаться, данных на мастере они не открывают.

**Итог:** для лабораторной можно жить с обоими — это удобнее. А с точки зрения «минимально необходимого» — достаточно одного REPLICATION SLAVE.



3. Устанавливаем копию БД на Slave Percona server:


```
[root@slave ~]# mysql -uroot -p'Otus#1234'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 11
Server version: 9.7.4-4 Percona Server (GPL), Release 4, Revision 931a1775

Copyright (c) 2009-2026 Percona LLC and/or its affiliates
Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.279 sec)

mysql> 
mysql> SOURCE /vagrant/master.sql
Query OK, 0 rows affected (0.000 sec)

Query OK, 0 rows affected (0.001 sec)

Query OK, 0 rows affected (0.000 sec)
<...>
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| bet                |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.514 sec)

mysql> 
mysql> use bet;
Database changed
mysql> show tables;
+---------------+
| Tables_in_bet |
+---------------+
| bookmaker     |
| competition   |
| market        |
| odds          |
| outcome       |
+---------------+
5 rows in set (0.229 sec)

mysql>  
mysql> SELECT @@server_id;
+-------------+
| @@server_id |
+-------------+
|           2 |
+-------------+
1 row in set (0.731 sec)

mysql> 
```

4. Включаем и проверяем репликацию

Раскомментируем на Slave server в файле /etc/my.cnf.d/05-binlog.cnf строки:

```
replicate-ignore-table=bet.events_on_demand
replicate-ignore-table=bet.v_same_event
```

Перед включением репликации проверяем доступность Master сервера с реплики с пользователем repl :

```
[root@slave ~]# mysql -h 192.168.56.150 -P 3306 -u repl -p -e "SELECT NOW(); SHOW BINARY LOG STATUS;"
Enter password: 
+---------------------+
| NOW()               |
+---------------------+
| 2026-12-19 16:27:30 |
+---------------------+
+------------------+----------+--------------+------------------+-------------------------------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set                         |
+------------------+----------+--------------+------------------+-------------------------------------------+
| mysql-bin.000002 |      546 |              |                  | eba69611-fba6-11f1-bde4-080027d8a108:1-41 |
+------------------+----------+--------------+------------------+-------------------------------------------+
[root@slave ~]#
```

**Примечание:** выполнение команды 'SHOW BINARY LOG STATUS;' обеспечивает ранее выданная дополнительная привилегия REPLICATION CLIENT пользователю repl.


Непосредственно включаем репликацию:

```
[root@slave ~]# mysql -uroot -p'Otus#1234'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 18
Server version: 9.7.4-4 Percona Server (GPL), Release 4, Revision 931a1775

Copyright (c) 2009-2026 Percona LLC and/or its affiliates
Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
mysql> STOP REPLICA;
Query OK, 0 rows affected, 1 warning (0.001 sec)

mysql> 
mysql> CHANGE REPLICATION SOURCE TO
    ->   SOURCE_HOST = "192.168.56.150",
    ->   SOURCE_PORT = 3306,
    ->   SOURCE_USER = "repl",
    ->   SOURCE_PASSWORD = "!OtusLinux2018",
    ->   SOURCE_AUTO_POSITION = 1,
    ->   GET_SOURCE_PUBLIC_KEY = 1;
Query OK, 0 rows affected, 2 warnings (0.150 sec)

mysql> START REPLICA;
Query OK, 0 rows affected (0.123 sec)

mysql> 
mysql> SHOW REPLICA STATUS\G
*************************** 1. row ***************************
             Replica_IO_State: Waiting for source to send event
                  Source_Host: 192.168.56.150
                  Source_User: repl
                  Source_Port: 3306
                Connect_Retry: 60
              Source_Log_File: mysql-bin.000004
          Read_Source_Log_Pos: 198
               Relay_Log_File: slave-relay-bin.000004
                Relay_Log_Pos: 415
        Relay_Source_Log_File: mysql-bin.000004
           Replica_IO_Running: Yes
          Replica_SQL_Running: Yes
              Replicate_Do_DB: 
          Replicate_Ignore_DB: 
           Replicate_Do_Table: 
       Replicate_Ignore_Table: bet.events_on_demand,bet.v_same_event
      Replicate_Wild_Do_Table: 
  Replicate_Wild_Ignore_Table: 
                   Last_Errno: 0
                   Last_Error: 
                 Skip_Counter: 0
          Exec_Source_Log_Pos: 198
              Relay_Log_Space: 883
              Until_Condition: None
               Until_Log_File: 
                Until_Log_Pos: 0
           Source_SSL_Allowed: Yes
           Source_SSL_CA_File: 
           Source_SSL_CA_Path: 
              Source_SSL_Cert: 
            Source_SSL_Cipher: 
               Source_SSL_Key: 
        Seconds_Behind_Source: 0
Source_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error: 
               Last_SQL_Errno: 0
               Last_SQL_Error: 
  Replicate_Ignore_Server_Ids: 
             Source_Server_Id: 1
                  Source_UUID: eba69611-fba6-11f1-bde4-080027d8a108
             Source_Info_File: mysql.slave_master_info
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
    Replica_SQL_Running_State: Replica has read all relay log; waiting for more updates
           Source_Retry_Count: 10
                  Source_Bind: 
      Last_IO_Error_Timestamp: 
     Last_SQL_Error_Timestamp: 
               Source_SSL_Crl: 
           Source_SSL_Crlpath: 
           Retrieved_Gtid_Set: eba69611-fba6-11f1-bde4-080027d8a108:40-41
            Executed_Gtid_Set: b7d3fdd9-fbc3-11f1-b347-080027d8a108:1-40,
eba69611-fba6-11f1-bde4-080027d8a108:1-41
                Auto_Position: 1
         Replicate_Rewrite_DB: 
                 Channel_Name: 
           Source_TLS_Version: 
       Source_public_key_path: 
        Get_Source_public_key: 1
            Network_Namespace: 
1 row in set (0.001 sec)

mysql> 
```

### 5. После успешного запуска реплики проверяем её работу

На мастере записываем новую запись в таблицу:

```
[root@master ~]# mysql -uroot -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 12
Server version: 9.7.4-4 Percona Server (GPL), Release 4, Revision 931a1775

Copyright (c) 2009-2026 Percona LLC and/or its affiliates
Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> USE bet;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> 
mysql> INSERT INTO bookmaker (id,bookmaker_name) VALUES(1,'1xbet');
Query OK, 1 row affected (0.660 sec)

mysql> SELECT * FROM bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  1 | 1xbet          |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
5 rows in set (0.002 sec)

mysql> 
```

После этого новая запись также появляется на Slave:

```
mysql> use bet;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> SELECT * FROM bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  1 | 1xbet          |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
5 rows in set (0.001 sec)

mysql> 
mysql> SELECT @@GLOBAL.gtid_executed;
+--------------------------------------------------------------------------------------+
| @@GLOBAL.gtid_executed                                                               |
+--------------------------------------------------------------------------------------+
| b7d3fdd9-fbc3-11f1-b347-080027d8a108:1-40,
eba69611-fba6-11f1-bde4-080027d8a108:1-42 |
+--------------------------------------------------------------------------------------+
1 row in set (0.001 sec)

mysql> 
```

На мастере данная транзакция также видна в бинлоге - но так как бинлог сконфигурирован в режиме ROW, то для просмотра транзакций в данном режиме необходимо использовать декодер (ключ -v утилиты mysqlbinlog):

```
[root@master ~]# mysql -uroot -p -e "SHOW BINARY LOG STATUS;"
Enter password: 
+------------------+----------+--------------+------------------+-------------------------------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set                         |
+------------------+----------+--------------+------------------+-------------------------------------------+
| mysql-bin.000004 |      491 |              |                  | eba69611-fba6-11f1-bde4-080027d8a108:1-42 |
+------------------+----------+--------------+------------------+-------------------------------------------+
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]# mysqlbinlog --include-gtids="eba69611-fba6-11f1-bde4-080027d8a108:42" /var/lib/mysql/mysql-bin.000004
# The proper term is pseudo_replica_mode, but we use this compatibility alias
# to make the statement usable on server versions 8.0.24 and older.
/*!50530 SET @@SESSION.PSEUDO_SLAVE_MODE=1*/;
/*!50003 SET @OLD_COMPLETION_TYPE=@@COMPLETION_TYPE,COMPLETION_TYPE=0*/;
DELIMITER /*!*/;
# at 4
#261220  2:37:44 server id 1  end_log_pos 127 CRC32 0xfd7045da 	Start: binlog v 4, server v 9.7.4-4 created 261220  2:37:44 at startup
# Warning: this binlog is either in use or was not closed properly.
ROLLBACK/*!*/;
BINLOG '
eD8naw8BAAAAewAAAH8AAAABAAQAOS43LjQtNAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAB4PydrEwANAAgAAAAABAAEAAAAYwAEGggAAAAAAAACAAAACgoKKioAEjQA
CigAAAHaRXD9
'/*!*/;
# at 127
#261220  2:37:44 server id 1  end_log_pos 198 CRC32 0xcc4e5fd3 	Previous-GTIDs
# eba69611-fba6-11f1-bde4-080027d8a108:40-41
# at 198
#261220  5:07:37 server id 1  end_log_pos 277 CRC32 0xaf101683 	GTID	last_committed=0	sequence_number=1	rbr_only=yesoriginal_committed_timestamp=1797743257500062	immediate_commit_timestamp=1797743257500062	transaction_length=293
/*!50718 SET TRANSACTION ISOLATION LEVEL READ COMMITTED*//*!*/;
# original_commit_timestamp=1797743257500062 (2026-12-20 05:07:37.500062 UTC)
# immediate_commit_timestamp=1797743257500062 (2026-12-20 05:07:37.500062 UTC)
/*!80001 SET @@session.original_commit_timestamp=1797743257500062*//*!*/;
/*!80014 SET @@session.original_server_version=90704*//*!*/;
/*!80014 SET @@session.immediate_server_version=90704*//*!*/;
SET @@SESSION.GTID_NEXT= 'eba69611-fba6-11f1-bde4-080027d8a108:42'/*!*/;
# at 277
#261220  5:07:37 server id 1  end_log_pos 353 CRC32 0x98c8bed8 	Query	thread_id=12	exec_time=0	error_code=0
SET TIMESTAMP=1797743257/*!*/;
SET @@session.pseudo_thread_id=12/*!*/;
SET @@session.foreign_key_checks=1, @@session.sql_auto_is_null=0, @@session.unique_checks=1, @@session.autocommit=1/*!*/;
SET @@session.sql_mode=1168113696/*!*/;
SET @@session.auto_increment_increment=1, @@session.auto_increment_offset=1/*!*/;
/*!\C utf8mb4 *//*!*/;
SET @@session.character_set_client=255,@@session.collation_connection=255,@@session.collation_server=255/*!*/;
SET @@session.lc_time_names=0/*!*/;
SET @@session.collation_database=DEFAULT/*!*/;
/*!80011 SET @@session.default_collation_for_utf8mb4=255*//*!*/;
BEGIN
/*!*/;
# at 353
#261220  5:07:37 server id 1  end_log_pos 413 CRC32 0x3a72047d 	Table_map: `bet`.`bookmaker` mapped to number 86
# has_generated_invisible_primary_key=0
# at 413
#261220  5:07:37 server id 1  end_log_pos 460 CRC32 0x61b9768c 	Write_rows: table id 86 flags: STMT_END_F USE_SQL_FOREIGN_KEY_F

BINLOG '
mWInaxMBAAAAPAAAAJ0BAAAAAFYAAAAAAAMAA2JldAAJYm9va21ha2VyAAIDDwL9AgIBAQACASF9
BHI6
mWInax4BAAAALwAAAMwBAAAAAFYAAAAAABEAAgAC/wABAAAABQAxeGJldIx2uWE=
'/*!*/;
# at 460
#261220  5:07:37 server id 1  end_log_pos 491 CRC32 0x7c8667ad 	Xid = 28
COMMIT/*!*/;
SET @@SESSION.GTID_NEXT= 'AUTOMATIC' /* added by mysqlbinlog */ /*!*/;
DELIMITER ;
# End of log file
/*!50003 SET COMPLETION_TYPE=@OLD_COMPLETION_TYPE*/;
/*!50530 SET @@SESSION.PSEUDO_SLAVE_MODE=0*/;
[root@master ~]# 
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]# mysqlbinlog --base64-output=DECODE-ROWS -v /var/lib/mysql/mysql-bin.000004
# The proper term is pseudo_replica_mode, but we use this compatibility alias
# to make the statement usable on server versions 8.0.24 and older.
/*!50530 SET @@SESSION.PSEUDO_SLAVE_MODE=1*/;
/*!50003 SET @OLD_COMPLETION_TYPE=@@COMPLETION_TYPE,COMPLETION_TYPE=0*/;
DELIMITER /*!*/;
# at 4
#261220  2:37:44 server id 1  end_log_pos 127 CRC32 0xfd7045da 	Start: binlog v 4, server v 9.7.4-4 created 261220  2:37:44 at startup
# Warning: this binlog is either in use or was not closed properly.
ROLLBACK/*!*/;
# at 127
#261220  2:37:44 server id 1  end_log_pos 198 CRC32 0xcc4e5fd3 	Previous-GTIDs
# eba69611-fba6-11f1-bde4-080027d8a108:40-41
# at 198
#261220  5:07:37 server id 1  end_log_pos 277 CRC32 0xaf101683 	GTID	last_committed=0	sequence_number=1	rbr_only=yesoriginal_committed_timestamp=1797743257500062	immediate_commit_timestamp=1797743257500062	transaction_length=293
/*!50718 SET TRANSACTION ISOLATION LEVEL READ COMMITTED*//*!*/;
# original_commit_timestamp=1797743257500062 (2026-12-20 05:07:37.500062 UTC)
# immediate_commit_timestamp=1797743257500062 (2026-12-20 05:07:37.500062 UTC)
/*!80001 SET @@session.original_commit_timestamp=1797743257500062*//*!*/;
/*!80014 SET @@session.original_server_version=90704*//*!*/;
/*!80014 SET @@session.immediate_server_version=90704*//*!*/;
SET @@SESSION.GTID_NEXT= 'eba69611-fba6-11f1-bde4-080027d8a108:42'/*!*/;
# at 277
#261220  5:07:37 server id 1  end_log_pos 353 CRC32 0x98c8bed8 	Query	thread_id=12	exec_time=0	error_code=0
SET TIMESTAMP=1797743257/*!*/;
SET @@session.pseudo_thread_id=12/*!*/;
SET @@session.foreign_key_checks=1, @@session.sql_auto_is_null=0, @@session.unique_checks=1, @@session.autocommit=1/*!*/;
SET @@session.sql_mode=1168113696/*!*/;
SET @@session.auto_increment_increment=1, @@session.auto_increment_offset=1/*!*/;
/*!\C utf8mb4 *//*!*/;
SET @@session.character_set_client=255,@@session.collation_connection=255,@@session.collation_server=255/*!*/;
SET @@session.lc_time_names=0/*!*/;
SET @@session.collation_database=DEFAULT/*!*/;
/*!80011 SET @@session.default_collation_for_utf8mb4=255*//*!*/;
BEGIN
/*!*/;
# at 353
#261220  5:07:37 server id 1  end_log_pos 413 CRC32 0x3a72047d 	Table_map: `bet`.`bookmaker` mapped to number 86
# has_generated_invisible_primary_key=0
# at 413
#261220  5:07:37 server id 1  end_log_pos 460 CRC32 0x61b9768c 	Write_rows: table id 86 flags: STMT_END_F USE_SQL_FOREIGN_KEY_F
### INSERT INTO `bet`.`bookmaker`
### SET
###   @1=1
###   @2='1xbet'
# at 460
#261220  5:07:37 server id 1  end_log_pos 491 CRC32 0x7c8667ad 	Xid = 28
COMMIT/*!*/;
SET @@SESSION.GTID_NEXT= 'AUTOMATIC' /* added by mysqlbinlog */ /*!*/;
DELIMITER ;
# End of log file
/*!50003 SET COMPLETION_TYPE=@OLD_COMPLETION_TYPE*/;
/*!50530 SET @@SESSION.PSEUDO_SLAVE_MODE=0*/;
[root@master ~]#
```

Выше видно, что с ключом -v транзакция видна в бинлоге мастера:

```
### INSERT INTO `bet`.`bookmaker`
### SET
###   @1=1
###   @2='1xbet'
# at 460
#261220  5:07:37 server id 1  end_log_pos 491 CRC32 0x7c8667ad 	Xid = 28
COMMIT/*!*/;
```

а без этого ключа она выглядит как бинарная строка закодированная в base64.


### 6. Vagrant + Ansible проект для для разворачивания и конфигурирования Percona server на Master и Slave

Общая структура проекта:

```
[admin_insta11@mv334 mysql_lab]$ tree
.
├── files
│   ├── 02-max-connections.cnf
│   ├── 03-performance.cnf
│   └── 04-slow-query.cnf
├── group_vars
│   ├── master.yml
│   ├── mysql_servers.yml
│   └── slave.yml
├── inventory.ini
├── playbook.yml
├── templates
│   ├── 01-base.cnf.j2
│   └── 05-binlog.cnf.j2
└── Vagrantfile

3 directories, 11 files
```

Vagrantfile для создания ВМ:

```
[admin_insta11@mv334 mysql_lab]$ cat Vagrantfile 
# -*- mode: ruby -*-
# vim: set ft=ruby :
BOX_NAME = ENV['VAGRANT_BOX'] || 'centos/7'


MACHINES = {
  :master => {
        :box_name => BOX_NAME,
        :ip_addr => '192.168.56.150'
  },
  :slave => {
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

Ниже приведены файлы проекта:

Общие файлы для Master и Slave:

```
[admin_insta11@mv334 mysql_lab]$ ll files
итого 12
-rw-rw-r-- 1 admin_insta11 admin_insta11  49 дек 20 10:22 02-max-connections.cnf
-rw-rw-r-- 1 admin_insta11 admin_insta11 724 дек 20 10:25 03-performance.cnf
-rw-rw-r-- 1 admin_insta11 admin_insta11  67 дек 20 10:26 04-slow-query.cnf
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ cat files/02-max-connections.cnf 
[mysqld]
wait-timeout = 60
max-connections = 500
[admin_insta11@mv334 mysql_lab]$ cat files/03-performance.cnf 
[mysqld]
skip-external-locking
key-buffer-size = 384M
max-allowed-packet = 16M
table-open-cache = 5000
sort-buffer-size = 64M
join-buffer-size = 64M
read-buffer-size = 2M
read-rnd-buffer-size = 8M
myisam-sort-buffer-size = 64M
thread-cache-size = 8
#query-cache-limit = 64M # этот параметр является неправильным в современной версии Percona
#query-cache-size = 1024M # этот параметр является неправильным в современной версии Percona
tmp-table-size = 1024M
max-heap-table-size = 1024M
#thread-concurrency = 8 # Из за этого параметра на Vagrant-овской виртуалке mysql не взлетает
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ cat files/04-slow-query.cnf 
[mysqld]
slow-query-log = 1
log-output = TABLE
long-query-time = 2
```

Файлы шаблонов, отличающиеся для Master и Slave:

```
[admin_insta11@mv334 mysql_lab]$ ll templates
итого 8
-rw-rw-r-- 1 admin_insta11 admin_insta11 221 дек 20 10:19 01-base.cnf.j2
-rw-rw-r-- 1 admin_insta11 admin_insta11 610 дек 20 10:28 05-binlog.cnf.j2
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ cat templates/01-base.cnf.j2 
[mysqld]
pid-file=/var/run/mysqld/mysqld.pid
log-error=/var/log/mysqld.log
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
symbolic-links=0

server-id = {{ server_id }}
innodb_file_per_table = 1
skip-name-resolve
[admin_insta11@mv334 mysql_lab]$ cat templates/05-binlog.cnf.j2 
[mysqld]
log-bin = mysql-bin
#expire-logs-days = 7 # этот параметр является неправильным в современной версии Percona
max-binlog-size = 16M
binlog-format = "ROW"

# GTID replication config
log-slave-updates = On
gtid-mode = On
enforce-gtid-consistency = On
{% if read_only | bool %}
read-only = On
{% endif %}

{% if replicate_ignore_tables | length > 0 %}
# Эта часть только для слэйва - исключаем репликацию таблиц
{% for t in replicate_ignore_tables %}
replicate-ignore-table={{ t }}
{% endfor %}
{% endif %}
```

Файлы переменных:

```
[admin_insta11@mv334 mysql_lab]$ ll group_vars
итого 12
-rw-rw-r-- 1 admin_insta11 admin_insta11  62 дек 20 10:17 master.yml
-rw-rw-r-- 1 admin_insta11 admin_insta11 116 дек 20 10:17 mysql_servers.yml
-rw-rw-r-- 1 admin_insta11 admin_insta11 104 дек 20 10:18 slave.yml
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ cat group_vars/mysql_servers.yml 
---
percona_release_rpm: "https://repo.percona.com/yum/percona-release-latest.noarch.rpm"
percona_repo: "ps-97-lts"
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ cat group_vars/master.yml 
---
server_id: 1
read_only: false
replicate_ignore_tables: []
[admin_insta11@mv334 mysql_lab]$ cat group_vars/slave.yml 
---
server_id: 2
read_only: true
replicate_ignore_tables:
  - bet.events_on_demand
  - bet.v_same_event
[admin_insta11@mv334 mysql_lab]$
```

Файл inventory:

```
[admin_insta11@mv334 mysql_lab]$ cat inventory.ini 
[mysql_servers]
master ansible_host=192.168.56.150 ansible_port=22 ansible_user=vagrant ansible_ssh_private_key_file=.vagrant/machines/master/virtualbox/private_key
slave  ansible_host=192.168.56.151 ansible_port=22 ansible_user=vagrant ansible_ssh_private_key_file=.vagrant/machines/slave/virtualbox/private_key

[mysql_servers:vars]
ansible_become=true
ansible_become_method=sudo

[master]
master

[slave]
slave

```

Файл ansible playbook:

```
[admin_insta11@mv334 mysql_lab]$ cat playbook.yml 
---
- name: Install and configure Percona Server for MySQL
  hosts: mysql_servers
  become: true

  tasks:
    - name: Show available MySQL modules (informational)
      ansible.builtin.command: dnf module list mysql
      register: mysql_modules
      changed_when: false

    - name: Disable default MySQL module
      ansible.builtin.command: dnf -y module disable mysql
      register: module_disable
      changed_when: "'Disabling' in module_disable.stdout"
      failed_when: >-
        module_disable.rc != 0 and
        'not' not in module_disable.stdout | lower

    - name: Install percona-release repository package
      ansible.builtin.dnf:
        name: "{{ percona_release_rpm }}"
        state: present
        disable_gpg_check: true

    - name: Import Percona GPG key
      ansible.builtin.rpm_key:
        state: present
        key: /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY

    - name: Enable Percona PS repository
      ansible.builtin.command: percona-release enable-only {{ percona_repo }} release
      register: percona_enable
      changed_when: "'enabled' in percona_enable.stdout | lower"

    - name: Install Percona Server
      ansible.builtin.dnf:
        name: percona-server-server
        state: present

    - name: Ensure !includedir /etc/my.cnf.d/ is present in /etc/my.cnf
      ansible.builtin.lineinfile:
        path: /etc/my.cnf
        line: "!includedir /etc/my.cnf.d/"
        state: present
        owner: root
        group: root
        mode: "0644"
      notify: Restart mysqld

    - name: Ensure /etc/my.cnf.d exists
      ansible.builtin.file:
        path: /etc/my.cnf.d
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Deploy base config (server-id)
      ansible.builtin.template:
        src: templates/01-base.cnf.j2
        dest: /etc/my.cnf.d/01-base.cnf
        owner: root
        group: root
        mode: "0644"
      notify: Restart mysqld

    - name: Deploy binlog/GTID config
      ansible.builtin.template:
        src: templates/05-binlog.cnf.j2
        dest: /etc/my.cnf.d/05-binlog.cnf
        owner: root
        group: root
        mode: "0644"
      notify: Restart mysqld

    - name: Deploy shared config files
      ansible.builtin.copy:
        src: "files/{{ item }}"
        dest: "/etc/my.cnf.d/{{ item }}"
        owner: root
        group: root
        mode: "0644"
      loop:
        - 02-max-connections.cnf
        - 03-performance.cnf
        - 04-slow-query.cnf
      notify: Restart mysqld

    - name: Ensure mysqld is enabled and started
      ansible.builtin.systemd:
        name: mysqld
        enabled: true
        state: started

  handlers:
    - name: Restart mysqld
      ansible.builtin.service:
        name: mysqld
        state: restarted
```

После создания ВМ запускаем проверяем доступ ansible, затем запускаем ansible playbook, ВМ успешно конфигурирутся:

```
[admin_insta11@mv334 mysql_lab]$ ansible all -i inventory.ini -m ping
[WARNING]: Found both group and host with same name: master
[WARNING]: Found both group and host with same name: slave
slave | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
master | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
[admin_insta11@mv334 mysql_lab]$
[admin_insta11@mv334 mysql_lab]$ ansible-playbook -i inventory.ini playbook.yml 
[WARNING]: Found both group and host with same name: slave
[WARNING]: Found both group and host with same name: master

PLAY [Install and configure Percona Server for MySQL] ****************************************************************

TASK [Gathering Facts] ***********************************************************************************************
ok: [slave]
ok: [master]

TASK [Show available MySQL modules (informational)] ******************************************************************
ok: [slave]
ok: [master]

TASK [Disable default MySQL module] **********************************************************************************
changed: [slave]
changed: [master]

TASK [Install percona-release repository package] ********************************************************************
changed: [master]
changed: [slave]

TASK [Import Percona GPG key] ****************************************************************************************
changed: [master]
changed: [slave]

TASK [Enable Percona PS repository] **********************************************************************************
ok: [master]
ok: [slave]

TASK [Install Percona Server] ****************************************************************************************
changed: [slave]
changed: [master]

TASK [Ensure !includedir /etc/my.cnf.d/ is present in /etc/my.cnf] ***************************************************
changed: [master]
changed: [slave]

TASK [Ensure /etc/my.cnf.d exists] ***********************************************************************************
ok: [master]
ok: [slave]

TASK [Deploy base config (server-id)] ********************************************************************************
changed: [master]
changed: [slave]

TASK [Deploy binlog/GTID config] *************************************************************************************
changed: [master]
changed: [slave]

TASK [Deploy shared config files] ************************************************************************************
changed: [slave] => (item=02-max-connections.cnf)
changed: [master] => (item=02-max-connections.cnf)
changed: [slave] => (item=03-performance.cnf)
changed: [slave] => (item=04-slow-query.cnf)
changed: [master] => (item=03-performance.cnf)
changed: [master] => (item=04-slow-query.cnf)

TASK [Ensure mysqld is enabled and started] **************************************************************************
changed: [slave]
changed: [master]

RUNNING HANDLER [Restart mysqld] *************************************************************************************
changed: [slave]
changed: [master]

PLAY RECAP ***********************************************************************************************************
master                     : ok=14   changed=10   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
slave                      : ok=14   changed=10   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

[admin_insta11@mv334 mysql_lab]$ 
```

Репозиторий для развёртывания и конфигурирования лабораторного стенда размещён по ссылке:

https://github.com/kosogoroff/mysql_lab.git


# КОНЕЦ

