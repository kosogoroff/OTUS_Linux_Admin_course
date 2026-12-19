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
 market              |
| odds               |
| outcome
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
            vb.customize ["modifyvm", :id, "--memory", "1024"]
            # Подключаем дополнительные диски
            #vb.customize ['createhd', '--filename', second_disk, '--format', 'VDI', '--size', 5 * 1024]
            #vb.customize ['storageattach', :id, '--storagectl', 'IDE', '--port', 0, '--device', 1, '--type', 'hdd', '--medium', second_disk]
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


