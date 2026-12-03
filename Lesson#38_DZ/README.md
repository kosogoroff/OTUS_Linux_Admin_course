#  Занятие 23.11.2026 "38 - LDAP. Централизованная авторизация и аутентификация"

LDAP

### Цель:

Научиться настраивать LDAP-сервер и подключать к нему LDAP-клиентов;

### Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


## Что нужно сделать?

Установить FreeIPA
    
Написать Ansible-playbook для конфигурации клиента

Дополнительное задание
3)* Настроить аутентификацию по SSH-ключам
4)** Firewall должен быть включен на сервере и на клиенте

# Решение

#### 1. Создание ВМ

Ниже приведён Vagrantfile для создания ВМ:

```
[admin_insta11@mv334 ldap_lab]$ cat Vagrantfile 
BOX_NAME = ENV['VAGRANT_BOX'] || 'centos/stream8'

Vagrant.configure("2") do |config|
    # Указываем ОС, версию, количество ядер и ОЗУ
    config.vm.box = BOX_NAME
 
    config.vm.provider :virtualbox do |v|
      v.memory = 4096
      v.cpus = 4
    end
  
    # Указываем имена хостов и их IP-адреса
    boxes = [
      { :name => "ipa.otus.lan",
        :ip => "192.168.57.10",
      },
      { :name => "client1.otus.lan",
        :ip => "192.168.57.11",
      },
      { :name => "client2.otus.lan",
        :ip => "192.168.57.12",
      }
    ]
    # Цикл запуска виртуальных машин
    boxes.each do |opts|
      config.vm.define opts[:name] do |config|
        config.vm.hostname = opts[:name]
        config.vm.network "private_network", ip: opts[:ip]
      end
    end
  end
```

После запуска ВМ создаются:

```
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ VAGRANT_BOX=almalinux9-stand-vb vagrant up
Bringing machine 'ipa.otus.lan' up with 'virtualbox' provider...
Bringing machine 'client1.otus.lan' up with 'virtualbox' provider...
Bringing machine 'client2.otus.lan' up with 'virtualbox' provider...
==> ipa.otus.lan: Importing base box 'almalinux9-stand-vb'...
==> ipa.otus.lan: Matching MAC address for NAT networking...
==> ipa.otus.lan: Setting the name of the VM: ldap_lab_ipaotuslan_1796136831801_54041
==> ipa.otus.lan: Clearing any previously set network interfaces...
==> ipa.otus.lan: Preparing network interfaces based on configuration...
    ipa.otus.lan: Adapter 1: nat
    ipa.otus.lan: Adapter 2: hostonly
==> ipa.otus.lan: Forwarding ports...
    ipa.otus.lan: 22 (guest) => 2222 (host) (adapter 1)
==> ipa.otus.lan: Running 'pre-boot' VM customizations...
==> ipa.otus.lan: Booting VM...
==> ipa.otus.lan: Waiting for machine to boot. This may take a few minutes...
    ipa.otus.lan: SSH address: 127.0.0.1:2222
    ipa.otus.lan: SSH username: vagrant
    ipa.otus.lan: SSH auth method: private key
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: Warning: Remote connection disconnect. Retrying...
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: Warning: Remote connection disconnect. Retrying...
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: Warning: Remote connection disconnect. Retrying...
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: Warning: Connection reset. Retrying...
    ipa.otus.lan: 
    ipa.otus.lan: Vagrant insecure key detected. Vagrant will automatically replace
    ipa.otus.lan: this with a newly generated keypair for better security.
    ipa.otus.lan: 
    ipa.otus.lan: Inserting generated public key within guest...
    ipa.otus.lan: Removing insecure key from the guest if it's present...
    ipa.otus.lan: Key inserted! Disconnecting and reconnecting using new SSH key...
==> ipa.otus.lan: Machine booted and ready!
==> ipa.otus.lan: Checking for guest additions in VM...
    ipa.otus.lan: The guest additions on this VM do not match the installed version of
    ipa.otus.lan: VirtualBox! In most cases this is fine, but in rare cases it can
    ipa.otus.lan: prevent things such as shared folders from working properly. If you see
    ipa.otus.lan: shared folder errors, please make sure the guest additions within the
    ipa.otus.lan: virtual machine match the version of VirtualBox you have installed on
    ipa.otus.lan: your host and reload your VM.
    ipa.otus.lan: 
    ipa.otus.lan: Guest Additions Version: 7.2.16
    ipa.otus.lan: VirtualBox Version: 7.1
==> ipa.otus.lan: Setting hostname...
==> ipa.otus.lan: Configuring and enabling network interfaces...
==> ipa.otus.lan: Mounting shared folders...
    ipa.otus.lan: /home/admin_insta11/ldap_lab => /vagrant
==> client1.otus.lan: Importing base box 'almalinux9-stand-vb'...
==> client1.otus.lan: Matching MAC address for NAT networking...
==> client1.otus.lan: Setting the name of the VM: ldap_lab_client1otuslan_1796136991769_88851
==> client1.otus.lan: Fixed port collision for 22 => 2222. Now on port 2200.
==> client1.otus.lan: Clearing any previously set network interfaces...
==> client1.otus.lan: Preparing network interfaces based on configuration...
    client1.otus.lan: Adapter 1: nat
    client1.otus.lan: Adapter 2: hostonly
==> client1.otus.lan: Forwarding ports...
    client1.otus.lan: 22 (guest) => 2200 (host) (adapter 1)
==> client1.otus.lan: Running 'pre-boot' VM customizations...
==> client1.otus.lan: Booting VM...
==> client1.otus.lan: Waiting for machine to boot. This may take a few minutes...
    client1.otus.lan: SSH address: 127.0.0.1:2200
    client1.otus.lan: SSH username: vagrant
    client1.otus.lan: SSH auth method: private key
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: Warning: Remote connection disconnect. Retrying...
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: Warning: Connection reset. Retrying...
    client1.otus.lan: 
    client1.otus.lan: Vagrant insecure key detected. Vagrant will automatically replace
    client1.otus.lan: this with a newly generated keypair for better security.
    client1.otus.lan: 
    client1.otus.lan: Inserting generated public key within guest...
    client1.otus.lan: Removing insecure key from the guest if it's present...
    client1.otus.lan: Key inserted! Disconnecting and reconnecting using new SSH key...
==> client1.otus.lan: Machine booted and ready!
==> client1.otus.lan: Checking for guest additions in VM...
    client1.otus.lan: The guest additions on this VM do not match the installed version of
    client1.otus.lan: VirtualBox! In most cases this is fine, but in rare cases it can
    client1.otus.lan: prevent things such as shared folders from working properly. If you see
    client1.otus.lan: shared folder errors, please make sure the guest additions within the
    client1.otus.lan: virtual machine match the version of VirtualBox you have installed on
    client1.otus.lan: your host and reload your VM.
    client1.otus.lan: 
    client1.otus.lan: Guest Additions Version: 7.2.16
    client1.otus.lan: VirtualBox Version: 7.1
==> client1.otus.lan: Setting hostname...
==> client1.otus.lan: Configuring and enabling network interfaces...
==> client1.otus.lan: Mounting shared folders...
    client1.otus.lan: /home/admin_insta11/ldap_lab => /vagrant
==> client2.otus.lan: Importing base box 'almalinux9-stand-vb'...
==> client2.otus.lan: Matching MAC address for NAT networking...
==> client2.otus.lan: Setting the name of the VM: ldap_lab_client2otuslan_1796137152589_5477
==> client2.otus.lan: Fixed port collision for 22 => 2222. Now on port 2201.
==> client2.otus.lan: Clearing any previously set network interfaces...
==> client2.otus.lan: Preparing network interfaces based on configuration...
    client2.otus.lan: Adapter 1: nat
    client2.otus.lan: Adapter 2: hostonly
==> client2.otus.lan: Forwarding ports...
    client2.otus.lan: 22 (guest) => 2201 (host) (adapter 1)
==> client2.otus.lan: Running 'pre-boot' VM customizations...
==> client2.otus.lan: Booting VM...
==> client2.otus.lan: Waiting for machine to boot. This may take a few minutes...
    client2.otus.lan: SSH address: 127.0.0.1:2201
    client2.otus.lan: SSH username: vagrant
    client2.otus.lan: SSH auth method: private key
    client2.otus.lan: Warning: Connection reset. Retrying...
    client2.otus.lan: Warning: Remote connection disconnect. Retrying...
    client2.otus.lan: Warning: Connection reset. Retrying...
    client2.otus.lan: Warning: Connection reset. Retrying...
    client2.otus.lan: Warning: Remote connection disconnect. Retrying...
    client2.otus.lan: Warning: Connection reset. Retrying...
    client2.otus.lan: Warning: Connection reset. Retrying...
    client2.otus.lan: Warning: Remote connection disconnect. Retrying...
    client2.otus.lan: Warning: Connection reset. Retrying...
    client2.otus.lan: 
    client2.otus.lan: Vagrant insecure key detected. Vagrant will automatically replace
    client2.otus.lan: this with a newly generated keypair for better security.
    client2.otus.lan: 
    client2.otus.lan: Inserting generated public key within guest...
    client2.otus.lan: Removing insecure key from the guest if it's present...
    client2.otus.lan: Key inserted! Disconnecting and reconnecting using new SSH key...
==> client2.otus.lan: Machine booted and ready!
==> client2.otus.lan: Checking for guest additions in VM...
    client2.otus.lan: The guest additions on this VM do not match the installed version of
    client2.otus.lan: VirtualBox! In most cases this is fine, but in rare cases it can
    client2.otus.lan: prevent things such as shared folders from working properly. If you see
    client2.otus.lan: shared folder errors, please make sure the guest additions within the
    client2.otus.lan: virtual machine match the version of VirtualBox you have installed on
    client2.otus.lan: your host and reload your VM.
    client2.otus.lan: 
    client2.otus.lan: Guest Additions Version: 7.2.16
    client2.otus.lan: VirtualBox Version: 7.1
==> client2.otus.lan: Setting hostname...
==> client2.otus.lan: Configuring and enabling network interfaces...
==> client2.otus.lan: Mounting shared folders...
    client2.otus.lan: /home/admin_insta11/ldap_lab => /vagrant
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ vagrant status
Current machine states:

ipa.otus.lan              running (virtualbox)
client1.otus.lan          running (virtualbox)
client2.otus.lan          running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
[admin_insta11@mv334 ldap_lab]$
```

1. Устанавливаем FreeIPA сервер:

Синхронизируем время по NTP, отключаем firewalld и SELinux：

```
[admin_insta11@mv334 ldap_lab]$ vagrant ssh ipa.otus.lan
[vagrant@ipa ~]$ 
[vagrant@ipa ~]$ sudo -i
[root@ipa ~]# 
[root@ipa ~]# timedatectl set-timezone Europe/Moscow
[root@ipa ~]# 
[root@ipa ~]# yum install -y chrony
AlmaLinux 9 - AppStream                                                                                                                                       1.4 MB/s |  14 MB     00:10    
AlmaLinux 9 - BaseOS                                                                                                                                          896 kB/s | 9.0 MB     00:10    
AlmaLinux 9 - Extras                                                                                                                                           13 kB/s |  33 kB     00:02    
Package chrony-4.8-1.el9.x86_64 is already installed.
Dependencies resolved.
Nothing to do.
Complete!
[root@ipa ~]# 
[root@ipa ~]# systemctl start chronyd
[root@ipa ~]# systemctl enable chronyd
[root@ipa ~]# 
[root@ipa ~]# datetimectl status
-bash: datetimectl: command not found
[root@ipa ~]# 
[root@ipa ~]# timedatectl status
               Local time: Tue 2026-12-01 18:04:38 MSK
           Universal time: Tue 2026-12-01 15:04:38 UTC
                 RTC time: Tue 2026-12-01 15:04:38
                Time zone: Europe/Moscow (MSK, +0300)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
[root@ipa ~]# 
[root@ipa ~]# systemctl stop firewalld
Failed to stop firewalld.service: Unit firewalld.service not loaded.
[root@ipa ~]# 
[root@ipa ~]# systemctl disable firewalld
Failed to disable unit: Unit file firewalld.service does not exist.
[root@ipa ~]# 
[root@ipa ~]# setenforce 0
[root@ipa ~]# 
[root@ipa ~]# vi /etc/selinux/config
[root@ipa ~]# 
[root@ipa ~]# cat /etc/selinux/config

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
# See also:
# https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/changing-selinux-states-and-modes_using-selinux#changing-selinux-modes-at-boot-time_changing-selinux-states-and-modes
#
# NOTE: Up to RHEL 8 release included, SELINUX=disabled would also
# fully disable SELinux during boot. If you need a system with SELinux
# fully disabled instead of SELinux running with no policy loaded, you
# need to pass selinux=0 to the kernel command line. You can use grubby
# to persistently set the bootloader to boot with selinux=0:
#
#    grubby --update-kernel ALL --args selinux=0
#
# To revert back to SELinux enabled:
#
#    grubby --update-kernel ALL --remove-args selinux
#
SELINUX=disabled
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted


[root@ipa ~]# 
[root@ipa ~]# vi /etc/hosts
[root@ipa ~]#
```

Устанавливаем пакет FreeIPA:

```
[root@ipa ~]# yum install -y @idm:DL1
Last metadata expiration check: 0:03:38 ago on Tue 01 Dec 2026 06:03:44 PM MSK.
Module or Group 'idm:DL1' is not available.
Error: Nothing to do.
[root@ipa ~]# 
[root@ipa ~]# 
[root@ipa ~]# yum install -y ipa-server
Last metadata expiration check: 0:04:09 ago on Tue 01 Dec 2026 06:03:44 PM MSK.
Dependencies resolved.
==============================================================================================================================================================================================
 Package                                                        Architecture                  Version                                                  Repository                        Size
==============================================================================================================================================================================================
Installing:
 ipa-server                                                     x86_64                        4.13.4-1.el9_9.1                                         appstream                        413 k
 samba-ndr-libs                                                 x86_64                        4.24.5-2.el9                                             baseos                           1.2 M
     replacing  samba-common-libs.x86_64 4.23.5-10.el9_8
Upgrading:
 dbus-libs                                                      x86_64                        1:1.12.20-10.el9                                         baseos                           151 k
 krb5-libs                                                      x86_64                        1.21.1-10.el9_9.2                                        baseos                           759 k
 libldb                                                         x86_64                        4.24.5-2.el9                                             baseos                           181 k
 libsss_certmap                                                 x86_64                        2.9.9-3.el9                                              baseos                            87 k
 libsss_idmap                                                   x86_64                        2.9.9-3.el9                                              baseos                            38 k
 libsss_nss_idmap                                               x86_64                        2.9.9-3.el9                                              baseos                            42 k
 libsss_sudo                                                    x86_64                        2.9.9-3.el9                                              baseos                            31 k
 libtalloc                                                      x86_64                        2.4.4-1.el9                                              baseos                            33 k
 libtdb                                                         x86_64                        1.4.15-1.el9                                             baseos                            53 k
 libwbclient                                                    x86_64                        4.24.5-2.el9                                             baseos                            43 k
 openldap                                                       x86_64                        2.6.13-1.el9                                             baseos                           266 k
 openssl                                                        x86_64                        1:3.5.9-1.el9_9                                          baseos                           1.4 M
 openssl-devel                                                  x86_64                        1:3.5.9-1.el9_9                                          appstream                        3.5 M
 openssl-fips-provider                                          x86_64                        1:3.5.9-1.el9_9                                          baseos                           816 k
 openssl-libs                                                   x86_64                        1:3.5.9-1.el9_9                                          baseos                           2.3 M
 policycoreutils                                                x86_64                        3.6-9.el9                                                baseos                           205 k
 python3-policycoreutils                                        noarch                        3.6-9.el9                                                appstream                        2.0 M
 samba-client-libs                                              x86_64                        4.24.5-2.el9                                             baseos                           3.1 M
 samba-common                                                   noarch                        4.24.5-2.el9                                             baseos                           180 k
 selinux-policy                                                 noarch                        38.1.86-1.el9                                            baseos                            41 k
 selinux-policy-targeted                                        noarch                        38.1.86-1.el9                                            baseos                           6.6 M
 sssd-client                                                    x86_64                        2.9.9-3.el9                                              baseos                           152 k
 sssd-common                                                    x86_64                        2.9.9-3.el9                                              baseos                           1.6 M
 sssd-kcm                                                       x86_64                        2.9.9-3.el9                                              baseos                           106 k
 sssd-nfs-idmap                                                 x86_64                        2.9.9-3.el9                                              baseos                            36 k
Installing dependencies:
 389-ds-base                                                    x86_64                        2.9.0-5.el9_9                                            appstream                        2.9 M
 389-ds-base-libs                                               x86_64                        2.9.0-5.el9_9                                            appstream                        1.5 M
 adobe-source-code-pro-fonts                                    noarch                        2.030.1.050-12.el9.1                                     baseos                           831 k
 adwaita-cursor-theme                                           noarch                        40.1.1-3.el9                                             appstream                        625 k
 adwaita-icon-theme                                             noarch                        40.1.1-3.el9                                             appstream                         11 M
 almalinux-logos-httpd                                          noarch                        90.7-1.el9                                               appstream                         18 k
 almalinux-logos-ipa                                            noarch                        90.7-1.el9                                               appstream                         33 k
 alsa-lib                                                       x86_64                        1.2.16.1-1.el9                                           appstream                        529 k
 apache-commons-cli                                             noarch                        1.4-20.el9                                               appstream                         69 k
 apache-commons-codec                                           noarch                        1.15-10.el9                                              appstream                        300 k
 apache-commons-io                                              noarch                        1:2.8.0-12.el9                                           appstream                        282 k
 apache-commons-lang3                                           noarch                        3.12.0-10.el9                                            appstream                        557 k
 apache-commons-logging                                         noarch                        1.2-33.el9                                               appstream                         75 k
 apache-commons-net                                             noarch                        3.6-17.el9                                               appstream                        288 k
 apr                                                            x86_64                        1.7.0-12.el9_3                                           appstream                        122 k
 apr-util                                                       x86_64                        1.6.1-23.el9_8.1                                         appstream                         94 k
 apr-util-bdb                                                   x86_64                        1.6.1-23.el9_8.1                                         appstream                         12 k
 at-spi2-atk                                                    x86_64                        2.38.0-4.el9                                             appstream                         86 k
 at-spi2-core                                                   x86_64                        2.40.3-1.el9                                             appstream                        176 k
 atk                                                            x86_64                        2.36.0-5.el9                                             appstream                        270 k
 augeas-libs                                                    x86_64                        1.14.1-3.el9                                             appstream                        373 k
 autofs                                                         x86_64                        1:5.1.7-68.el9                                           baseos                           364 k
 bind-libs                                                      x86_64                        32:9.16.50-12.el9_9.1                                    appstream                        1.3 M
 bind-license                                                   noarch                        32:9.16.50-12.el9_9.1                                    appstream                         14 k
 bind-utils                                                     x86_64                        32:9.16.50-12.el9_9.1                                    appstream                        206 k
 bluez-libs                                                     x86_64                        5.87+1.git30db66dc971b-1.el9_8                           baseos                            82 k
 cairo                                                          x86_64                        1.17.4-7.el9                                             appstream                        659 k
 cairo-gobject                                                  x86_64                        1.17.4-7.el9                                             appstream                         18 k
 certmonger                                                     x86_64                        0.79.21-1.el9                                            appstream                        601 k
 colord-libs                                                    x86_64                        1.4.5-6.el9_6                                            appstream                        228 k
 copy-jdk-configs                                               noarch                        4.0-3.el9                                                appstream                         27 k
 cups-libs                                                      x86_64                        1:2.3.3op2-39.el9_8                                      baseos                           261 k
 cyrus-sasl-gssapi                                              x86_64                        2.1.27-22.el9                                            baseos                            24 k
 cyrus-sasl-md5                                                 x86_64                        2.1.27-22.el9                                            appstream                         40 k
 cyrus-sasl-plain                                               x86_64                        2.1.27-22.el9                                            baseos                            21 k
 dbus-tools                                                     x86_64                        1:1.12.20-10.el9                                         baseos                            50 k
 ecj                                                            noarch                        1:4.20-17.el9                                            appstream                        1.9 M
 fdk-aac-free                                                   x86_64                        2.0.0-8.el9                                              appstream                        324 k
 fftw-libs-single                                               x86_64                        3.3.8-14.el9                                             appstream                        933 k
 flac-libs                                                      x86_64                        1.3.3-10.el9_2.1                                         appstream                        217 k
 fontawesome-fonts                                              noarch                        1:4.7.0-13.el9                                           appstream                        204 k
 fontconfig                                                     x86_64                        2.14.0-2.el9_1                                           appstream                        274 k
 freetype                                                       x86_64                        2.10.4-10.el9_5                                          baseos                           385 k
 fribidi                                                        x86_64                        1.0.10-6.el9.2                                           appstream                         84 k
 fstrm                                                          x86_64                        0.6.1-3.el9                                              appstream                         27 k
 gdk-pixbuf2                                                    x86_64                        2.42.6-6.el9_8.1                                         appstream                        465 k
 gdk-pixbuf2-modules                                            x86_64                        2.42.6-6.el9_8.1                                         appstream                         83 k
 glib-networking                                                x86_64                        2.68.3-3.el9_9.1                                         baseos                           167 k
 graphite2                                                      x86_64                        1.3.14-9.el9                                             baseos                            94 k
 gsettings-desktop-schemas                                      x86_64                        40.0-8.el9_7                                             baseos                           665 k
 gsm                                                            x86_64                        1.0.19-6.el9                                             appstream                         33 k
 gstreamer1                                                     x86_64                        1.22.12-3.el9_9.1                                        appstream                        1.4 M
 gtk-update-icon-cache                                          x86_64                        3.24.31-11.el9                                           appstream                         32 k
 harfbuzz                                                       x86_64                        2.7.4-10.el9                                             baseos                           623 k
 hicolor-icon-theme                                             noarch                        0.17-13.el9                                              appstream                         65 k
 httpcomponents-client                                          noarch                        4.5.13-7.el9                                             appstream                        655 k
 httpcomponents-core                                            noarch                        4.4.13-11.el9                                            appstream                        631 k
 httpd                                                          x86_64                        2.4.62-13.el9_8.9                                        appstream                         47 k
 httpd-core                                                     x86_64                        2.4.62-13.el9_8.9                                        appstream                        1.4 M
 httpd-filesystem                                               noarch                        2.4.62-13.el9_8.9                                        appstream                         14 k
 httpd-tools                                                    x86_64                        2.4.62-13.el9_8.9                                        appstream                         81 k
 idm-jss                                                        x86_64                        5.7.0-1.el9                                              appstream                        1.4 M
 idm-jss-tomcat                                                 x86_64                        5.7.0-1.el9                                              appstream                         39 k
 idm-ldapjdk                                                    noarch                        5.6.0-1.el9                                              appstream                        468 k
 idm-pki-acme                                                   noarch                        11.7.1-2.el9_9                                           appstream                        183 k
 idm-pki-base                                                   noarch                        11.7.1-2.el9_9                                           appstream                        258 k
 idm-pki-ca                                                     noarch                        11.7.1-2.el9_9                                           appstream                        2.0 M
 idm-pki-java                                                   noarch                        11.7.1-2.el9_9                                           appstream                        732 k
 idm-pki-kra                                                    noarch                        11.7.1-2.el9_9                                           appstream                        391 k
 idm-pki-server                                                 noarch                        11.7.1-2.el9_9                                           appstream                        3.4 M
 idm-pki-tools                                                  x86_64                        11.7.1-2.el9_9                                           appstream                        916 k
 ipa-client                                                     x86_64                        4.13.4-1.el9_9.1                                         appstream                        135 k
 ipa-client-common                                              noarch                        4.13.4-1.el9_9.1                                         appstream                         46 k
 ipa-common                                                     noarch                        4.13.4-1.el9_9.1                                         appstream                        815 k
 ipa-healthcheck-core                                           noarch                        0.19-1.el9                                               appstream                         57 k
 ipa-selinux                                                    noarch                        4.13.4-1.el9_9.1                                         appstream                         40 k
 ipa-server-common                                              noarch                        4.13.4-1.el9_9.1                                         appstream                        2.8 M
 jakarta-activation                                             noarch                        1.2.2-8.el9                                              appstream                         77 k
 jakarta-annotations                                            noarch                        1.3.5-16.el9                                             appstream                         44 k
 java-17-openjdk                                                x86_64                        1:17.0.21.1.2-2.2.el9.alma.1                             appstream                        426 k
 java-17-openjdk-devel                                          x86_64                        1:17.0.21.1.2-2.2.el9.alma.1                             appstream                        4.7 M
 java-17-openjdk-headless                                       x86_64                        1:17.0.21.1.2-2.2.el9.alma.1                             appstream                         44 M
 javapackages-filesystem                                        noarch                        6.4.0-1.el9                                              appstream                         10 k
 javapackages-tools                                             noarch                        6.4.0-1.el9                                              appstream                         31 k
 jaxb-api                                                       noarch                        2.3.3-5.el9                                              appstream                        108 k
 jbigkit-libs                                                   x86_64                        2.1-23.el9                                               appstream                         52 k
 jboss-jaxrs-2.0-api                                            noarch                        1.0.0-16.el9                                             appstream                        111 k
 jboss-logging                                                  noarch                        3.4.1-9.el9                                              appstream                         57 k
 jboss-logging-tools                                            noarch                        2.2.1-7.el9                                              appstream                        220 k
 jdeparser                                                      noarch                        2.0.3-12.el9                                             appstream                        216 k
 krb5-pkinit                                                    x86_64                        1.21.1-10.el9_9.2                                        baseos                            61 k
 krb5-server                                                    x86_64                        1.21.1-10.el9_9.2                                        baseos                           295 k
 krb5-workstation                                               x86_64                        1.21.1-10.el9_9.2                                        baseos                           498 k
 lcms2                                                          x86_64                        2.12-3.el9                                               appstream                        166 k
 libX11                                                         x86_64                        1.8.12-1.el9_9.1                                         appstream                        647 k
 libX11-common                                                  noarch                        1.8.12-1.el9_9.1                                         appstream                        144 k
 libXau                                                         x86_64                        1.0.9-8.el9                                              appstream                         30 k
 libXcomposite                                                  x86_64                        0.4.5-7.el9                                              appstream                         23 k
 libXcursor                                                     x86_64                        1.2.0-7.el9                                              appstream                         30 k
 libXdamage                                                     x86_64                        1.1.5-7.el9                                              appstream                         22 k
 libXext                                                        x86_64                        1.3.4-8.el9                                              appstream                         39 k
 libXfixes                                                      x86_64                        5.0.3-16.el9                                             appstream                         19 k
 libXft                                                         x86_64                        2.3.3-8.el9                                              appstream                         61 k
 libXi                                                          x86_64                        1.7.10-8.el9_9.3                                         appstream                         39 k
 libXinerama                                                    x86_64                        1.1.4-10.el9                                             appstream                         14 k
 libXrandr                                                      x86_64                        1.5.2-8.el9                                              appstream                         27 k
 libXrender                                                     x86_64                        0.9.10-17.el9_9.1                                        appstream                         26 k
 libXtst                                                        x86_64                        1.2.3-16.el9_9.1                                         appstream                         20 k
 libasyncns                                                     x86_64                        0.8-22.el9                                               appstream                         29 k
 libcanberra                                                    x86_64                        0.30-27.el9                                              appstream                         85 k
 libdb-utils                                                    x86_64                        5.3.28-57.el9_6                                          appstream                        137 k
 libepoxy                                                       x86_64                        1.5.5-4.el9                                              appstream                        242 k
 libfontenc                                                     x86_64                        1.1.3-17.el9                                             appstream                         30 k
 libgusb                                                        x86_64                        0.3.8-2.el9                                              baseos                            50 k
 libipa_hbac                                                    x86_64                        2.9.9-3.el9                                              baseos                            32 k
 libjose                                                        x86_64                        14-1.el9                                                 appstream                         63 k
 libjpeg-turbo                                                  x86_64                        2.0.90-7.el9                                             appstream                        174 k
 libkadm5                                                       x86_64                        1.21.1-10.el9_9.2                                        baseos                            78 k
 libldac                                                        x86_64                        2.0.2.3-10.el9                                           appstream                         40 k
 libmaxminddb                                                   x86_64                        1.5.2-4.el9                                              appstream                         32 k
 libnsl2                                                        x86_64                        2.0.0-1.el9                                              appstream                         30 k
 libogg                                                         x86_64                        2:1.3.4-6.el9                                            appstream                         32 k
 libpng                                                         x86_64                        2:1.6.37-17.el9                                          baseos                           116 k
 libproxy                                                       x86_64                        0.4.15-35.el9                                            baseos                            73 k
 libsbc                                                         x86_64                        1.4-10.el9                                               appstream                         43 k
 libsndfile                                                     x86_64                        1.0.31-10.el9                                            appstream                        205 k
 libsoup                                                        x86_64                        2.72.0-17.el9_9.6                                        appstream                        391 k
 libsss_autofs                                                  x86_64                        2.9.9-3.el9                                              baseos                            35 k
 libstemmer                                                     x86_64                        0-18.585svn.el9                                          appstream                         82 k
 libtiff                                                        x86_64                        4.4.0-18.el9_8.1                                         appstream                        196 k
 libtracker-sparql                                              x86_64                        3.1.2-3.el9_1                                            appstream                        316 k
 libuv                                                          x86_64                        1:1.42.0-2.el9_4                                         appstream                        146 k
 libvorbis                                                      x86_64                        1:1.3.7-5.el9                                            appstream                        192 k
 libwayland-client                                              x86_64                        1.21.0-1.el9                                             appstream                         32 k
 libwayland-cursor                                              x86_64                        1.21.0-1.el9                                             appstream                         18 k
 libwayland-egl                                                 x86_64                        1.21.0-1.el9                                             appstream                         12 k
 libwebp                                                        x86_64                        1.2.0-8.el9_3                                            appstream                        276 k
 libxcb                                                         x86_64                        1.13.1-9.el9                                             appstream                        225 k
 libxkbcommon                                                   x86_64                        1.0.3-4.el9                                              appstream                        132 k
 libxslt                                                        x86_64                        1.1.34-16.el9                                            appstream                        240 k
 lksctp-tools                                                   x86_64                        1.0.19-3.el9_4                                           baseos                            96 k
 lua                                                            x86_64                        5.4.4-4.el9                                              appstream                        187 k
 lua-posix                                                      x86_64                        35.0-8.el9                                               appstream                        131 k
 mailcap                                                        noarch                        2.1.49-5.el9                                             baseos                            32 k
 mkfontscale                                                    x86_64                        1.2.1-3.el9                                              appstream                         31 k
 mod_auth_gssapi                                                x86_64                        1.6.3-7.el9                                              appstream                         73 k
 mod_lookup_identity                                            x86_64                        1.0.0-15.el9                                             appstream                         27 k
 mod_session                                                    x86_64                        2.4.62-13.el9_8.9                                        appstream                         48 k
 mod_ssl                                                        x86_64                        1:2.4.62-13.el9_8.9                                      appstream                        112 k
 nspr                                                           x86_64                        4.39.0-5.el9_6                                           appstream                        134 k
 nss                                                            x86_64                        3.124.0-5.el9_6                                          appstream                        726 k
 nss-softokn                                                    x86_64                        3.124.0-5.el9_6                                          appstream                        411 k
 nss-softokn-freebl                                             x86_64                        3.124.0-5.el9_6                                          appstream                        381 k
 nss-sysinit                                                    x86_64                        3.124.0-5.el9_6                                          appstream                         18 k
 nss-tools                                                      x86_64                        3.124.0-5.el9_6                                          appstream                        434 k
 nss-util                                                       x86_64                        3.124.0-5.el9_6                                          appstream                         90 k
 oddjob                                                         x86_64                        0.34.7-7.el9                                             appstream                         63 k
 oddjob-mkhomedir                                               x86_64                        0.34.7-7.el9                                             appstream                         26 k
 open-sans-fonts                                                noarch                        1.10-16.el9                                              appstream                        471 k
 openldap-clients                                               x86_64                        2.6.13-1.el9                                             baseos                           173 k
 openssl-perl                                                   x86_64                        1:3.5.9-1.el9_9                                          appstream                         29 k
 opus                                                           x86_64                        1.3.1-10.el9                                             appstream                        199 k
 pango                                                          x86_64                        1.48.7-4.el9                                             appstream                        299 k
 pipewire-jack-audio-connection-kit-libs                        x86_64                        1.4.11-1.1.el9_9                                         appstream                        151 k
 pipewire-libs                                                  x86_64                        1.4.11-1.1.el9_9                                         appstream                        2.4 M
 pixman                                                         x86_64                        0.40.0-6.el9_3                                           appstream                        268 k
 pki-jackson-annotations                                        noarch                        2.21-1.el9_8                                             appstream                         83 k
 pki-jackson-core                                               noarch                        2.21.6-1.el9_9.1                                         appstream                        462 k
 pki-jackson-databind                                           noarch                        2.21.6-1.el9_9.1                                         appstream                        1.6 M
 pki-jackson-jaxrs-json-provider                                noarch                        2.21.6-1.el9_9                                           appstream                         21 k
 pki-jackson-jaxrs-providers                                    noarch                        2.21.6-1.el9_9                                           appstream                         47 k
 pki-jackson-module-jaxb-annotations                            noarch                        2.21.6-1.el9_9                                           appstream                         47 k
 pki-resteasy-client                                            noarch                        3.0.26-20.el9_9.1                                        appstream                        161 k
 pki-resteasy-core                                              noarch                        3.0.26-20.el9_9.1                                        appstream                        805 k
 pki-resteasy-jackson2-provider                                 noarch                        3.0.26-20.el9_9.1                                        appstream                         27 k
 pki-resteasy-servlet-initializer                               noarch                        3.0.26-20.el9_9.1                                        appstream                         21 k
 policycoreutils-python-utils                                   noarch                        3.6-9.el9                                                appstream                         70 k
 publicsuffix-list                                              noarch                        20210518-3.el9                                           appstream                         82 k
 pulseaudio-libs                                                x86_64                        15.0-3.el9                                               appstream                        664 k
 python3-argcomplete                                            noarch                        1.12.0-5.el9                                             appstream                         61 k
 python3-augeas                                                 noarch                        0.5.0-25.el9                                             appstream                         27 k
 python3-cffi                                                   x86_64                        1.14.5-5.el9                                             baseos                           241 k
 python3-cryptography                                           x86_64                        36.0.1-5.el9_6                                           baseos                           1.2 M
 python3-decorator                                              noarch                        4.4.2-6.el9                                              baseos                            27 k
 python3-dns                                                    noarch                        2.6.1-3.el9                                              baseos                           407 k
 python3-gssapi                                                 x86_64                        1.6.9-5.el9                                              appstream                        457 k
 python3-idm-pki                                                noarch                        11.7.1-2.el9_9                                           appstream                        163 k
 python3-ipaclient                                              noarch                        4.13.4-1.el9_9.1                                         appstream                        502 k
 python3-ipalib                                                 noarch                        4.13.4-1.el9_9.1                                         appstream                        613 k
 python3-ipaserver                                              noarch                        4.13.4-1.el9_9.1                                         appstream                        1.4 M
 python3-jwcrypto                                               noarch                        1.6.1-1.el9_9                                            appstream                        108 k
 python3-kdcproxy                                               noarch                        1.1.0-1.el9                                              appstream                         37 k
 python3-ldap                                                   x86_64                        3.4.7-1.el9                                              appstream                        215 k
 python3-lib389                                                 noarch                        2.9.0-5.el9_9                                            appstream                        993 k
 python3-libipa_hbac                                            x86_64                        2.9.9-3.el9                                              baseos                            26 k
 python3-lxml                                                   x86_64                        4.6.5-3.el9_8.1                                          appstream                        1.2 M
 python3-mod_wsgi                                               x86_64                        4.7.1-12.el9_6                                           appstream                        930 k
 python3-netaddr                                                noarch                        0.10.1-3.el9                                             appstream                        1.5 M
 python3-ply                                                    noarch                        3.11-14.el9                                              baseos                           103 k
 python3-psutil                                                 x86_64                        5.8.0-12.el9                                             appstream                        205 k
 python3-pyasn1                                                 noarch                        0.6.4-1.el9                                              appstream                        137 k
 python3-pyasn1-modules                                         noarch                        0.6.4-1.el9                                              appstream                        248 k
 python3-pycparser                                              noarch                        2.20-6.el9                                               baseos                           124 k
 python3-pyusb                                                  noarch                        1.0.2-13.el9                                             appstream                         83 k
 python3-qrcode                                                 noarch                        8.0-2.el9                                                appstream                         93 k
 python3-sss                                                    x86_64                        2.9.9-3.el9                                              baseos                            28 k
 python3-sss-murmur                                             x86_64                        2.9.9-3.el9                                              baseos                            16 k
 python3-sssdconfig                                             noarch                        2.9.9-3.el9                                              baseos                            58 k
 python3-yubico                                                 noarch                        1.3.3-7.el9                                              appstream                         60 k
 rtkit                                                          x86_64                        0.11-29.el9                                              appstream                         55 k
 samba-core-libs                                                x86_64                        4.24.5-2.el9                                             baseos                           486 k
 slapi-nis                                                      x86_64                        0.60.0-5.el9_3                                           appstream                        145 k
 slf4j                                                          noarch                        1.7.30-16.el9                                            appstream                         68 k
 slf4j-jdk14                                                    noarch                        1.7.30-16.el9                                            appstream                         16 k
 softhsm                                                        x86_64                        2.6.1-11.el9                                             appstream                        442 k
 sound-theme-freedesktop                                        noarch                        0.8-17.el9                                               appstream                        377 k
 sscg                                                           x86_64                        4.0.3-2.el9                                              appstream                         49 k
 sssd-common-pac                                                x86_64                        2.9.9-3.el9                                              baseos                            93 k
 sssd-dbus                                                      x86_64                        2.9.9-3.el9                                              baseos                           132 k
 sssd-idp                                                       x86_64                        2.9.9-3.el9                                              appstream                         38 k
 sssd-ipa                                                       x86_64                        2.9.9-3.el9                                              baseos                           286 k
 sssd-krb5                                                      x86_64                        2.9.9-3.el9                                              baseos                            69 k
 sssd-krb5-common                                               x86_64                        2.9.9-3.el9                                              baseos                            92 k
 sssd-tools                                                     x86_64                        2.9.9-3.el9                                              baseos                           160 k
 tomcat                                                         noarch                        1:9.0.121-3.el9_9                                        appstream                         95 k
 tomcat-el-3.0-api                                              noarch                        1:9.0.121-3.el9_9                                        appstream                        108 k
 tomcat-jsp-2.3-api                                             noarch                        1:9.0.121-3.el9_9                                        appstream                         76 k
 tomcat-lib                                                     noarch                        1:9.0.121-3.el9_9                                        appstream                        6.1 M
 tomcat-servlet-4.0-api                                         noarch                        1:9.0.121-3.el9_9                                        appstream                        287 k
 ttmkfdir                                                       x86_64                        3.0.9-65.el9                                             appstream                         52 k
 tzdata-java                                                    noarch                        2026f-1.el9_9                                            appstream                        145 k
 webkit2gtk3-jsc                                                x86_64                        2.54.3-1.el9_9                                           appstream                        9.1 M
 webrtc-audio-processing                                        x86_64                        0.3.1-8.el9                                              appstream                        304 k
 wireplumber                                                    x86_64                        0.5.12-1.el9                                             appstream                        105 k
 wireplumber-libs                                               x86_64                        0.5.12-1.el9                                             appstream                        423 k
 words                                                          noarch                        3.0-39.el9                                               baseos                           1.2 M
 xkeyboard-config                                               noarch                        2.33-2.el9                                               appstream                        783 k
 xml-common                                                     noarch                        0.6.3-58.el9                                             appstream                         31 k
 xml-commons-apis                                               noarch                        1.4.01-39.el9                                            appstream                        229 k
 xml-commons-resolver                                           noarch                        1.2-42.el9                                               appstream                        108 k
 xorg-x11-fonts-Type1                                           noarch                        7.5-33.el9                                               appstream                        499 k
Installing weak dependencies:
 abattis-cantarell-fonts                                        noarch                        0.301-4.el9                                              appstream                        364 k
 apr-util-openssl                                               x86_64                        1.6.1-23.el9_8.1                                         appstream                         14 k
 bash-completion                                                noarch                        1:2.11-5.el9                                             baseos                           291 k
 dconf                                                          x86_64                        0.40.0-6.el9                                             appstream                        108 k
 gtk3                                                           x86_64                        3.24.31-11.el9                                           appstream                        4.8 M
 libcanberra-gtk3                                               x86_64                        0.30-27.el9                                              appstream                         31 k
 libproxy-webkitgtk4                                            x86_64                        0.4.15-35.el9                                            appstream                         20 k
 mod_http2                                                      x86_64                        2.0.26-7.el9_9.1                                         appstream                        164 k
 mod_lua                                                        x86_64                        2.4.62-13.el9_8.9                                        appstream                         61 k
 pipewire                                                       x86_64                        1.4.11-1.1.el9_9                                         appstream                        124 k
 pipewire-alsa                                                  x86_64                        1.4.11-1.1.el9_9                                         appstream                         66 k
 pipewire-jack-audio-connection-kit                             x86_64                        1.4.11-1.1.el9_9                                         appstream                        7.6 k
 pipewire-pulseaudio                                            x86_64                        1.4.11-1.1.el9_9                                         appstream                        203 k
 sssd-passkey                                                   x86_64                        2.9.9-3.el9                                              baseos                            44 k
 tracker                                                        x86_64                        3.1.2-3.el9_1                                            appstream                        538 k

Transaction Summary
==============================================================================================================================================================================================
Install  258 Packages
Upgrade   25 Packages

Total download size: 180 M
Downloading Packages:
(1/283): abattis-cantarell-fonts-0.301-4.el9.noarch.rpm                                                                                                       567 kB/s | 364 kB     00:00    
(2/283): adwaita-cursor-theme-40.1.1-3.el9.noarch.rpm                                                                                                         1.6 MB/s | 625 kB     00:00    
(3/283): 389-ds-base-libs-2.9.0-5.el9_9.x86_64.rpm                                                                                                            1.3 MB/s | 1.5 MB     00:01    
(4/283): almalinux-logos-httpd-90.7-1.el9.noarch.rpm                                                                                                          135 kB/s |  18 kB     00:00    
(5/283): almalinux-logos-ipa-90.7-1.el9.noarch.rpm                                                                                                            212 kB/s |  33 kB     00:00    
(6/283): 389-ds-base-2.9.0-5.el9_9.x86_64.rpm                                                                                                                 1.9 MB/s | 2.9 MB     00:01    
(7/283): apache-commons-cli-1.4-20.el9.noarch.rpm                                                                                                             486 kB/s |  69 kB     00:00    
(8/283): alsa-lib-1.2.16.1-1.el9.x86_64.rpm                                                                                                                   1.6 MB/s | 529 kB     00:00    
(9/283): apache-commons-codec-1.15-10.el9.noarch.rpm                                                                                                          1.3 MB/s | 300 kB     00:00    
(10/283): apache-commons-io-2.8.0-12.el9.noarch.rpm                                                                                                           1.1 MB/s | 282 kB     00:00    
(11/283): apache-commons-logging-1.2-33.el9.noarch.rpm                                                                                                        524 kB/s |  75 kB     00:00    
(12/283): apache-commons-lang3-3.12.0-10.el9.noarch.rpm                                                                                                       1.6 MB/s | 557 kB     00:00    
(13/283): apache-commons-net-3.6-17.el9.noarch.rpm                                                                                                            1.1 MB/s | 288 kB     00:00    
(14/283): apr-1.7.0-12.el9_3.x86_64.rpm                                                                                                                       804 kB/s | 122 kB     00:00    
(15/283): apr-util-1.6.1-23.el9_8.1.x86_64.rpm                                                                                                                663 kB/s |  94 kB     00:00    
(16/283): apr-util-bdb-1.6.1-23.el9_8.1.x86_64.rpm                                                                                                             90 kB/s |  12 kB     00:00    
(17/283): apr-util-openssl-1.6.1-23.el9_8.1.x86_64.rpm                                                                                                        108 kB/s |  14 kB     00:00    
(18/283): at-spi2-atk-2.38.0-4.el9.x86_64.rpm                                                                                                                 595 kB/s |  86 kB     00:00    
(19/283): at-spi2-core-2.40.3-1.el9.x86_64.rpm                                                                                                                1.1 MB/s | 176 kB     00:00    
(20/283): atk-2.36.0-5.el9.x86_64.rpm                                                                                                                         1.0 MB/s | 270 kB     00:00    
(21/283): augeas-libs-1.14.1-3.el9.x86_64.rpm                                                                                                                 1.4 MB/s | 373 kB     00:00    
(22/283): bind-license-9.16.50-12.el9_9.1.noarch.rpm                                                                                                          108 kB/s |  14 kB     00:00    
(23/283): bind-utils-9.16.50-12.el9_9.1.x86_64.rpm                                                                                                            1.0 MB/s | 206 kB     00:00    
(24/283): bind-libs-9.16.50-12.el9_9.1.x86_64.rpm                                                                                                             2.1 MB/s | 1.3 MB     00:00    
(25/283): cairo-gobject-1.17.4-7.el9.x86_64.rpm                                                                                                               116 kB/s |  18 kB     00:00    
(26/283): cairo-1.17.4-7.el9.x86_64.rpm                                                                                                                       1.9 MB/s | 659 kB     00:00    
(27/283): colord-libs-1.4.5-6.el9_6.x86_64.rpm                                                                                                                1.2 MB/s | 228 kB     00:00    
(28/283): certmonger-0.79.21-1.el9.x86_64.rpm                                                                                                                 1.7 MB/s | 601 kB     00:00    
(29/283): copy-jdk-configs-4.0-3.el9.noarch.rpm                                                                                                               203 kB/s |  27 kB     00:00    
(30/283): cyrus-sasl-md5-2.1.27-22.el9.x86_64.rpm                                                                                                             295 kB/s |  40 kB     00:00    
(31/283): dconf-0.40.0-6.el9.x86_64.rpm                                                                                                                       753 kB/s | 108 kB     00:00    
(32/283): adwaita-icon-theme-40.1.1-3.el9.noarch.rpm                                                                                                          2.8 MB/s |  11 MB     00:03    
(33/283): fdk-aac-free-2.0.0-8.el9.x86_64.rpm                                                                                                                 587 kB/s | 324 kB     00:00    
(34/283): flac-libs-1.3.3-10.el9_2.1.x86_64.rpm                                                                                                               1.3 MB/s | 217 kB     00:00    
(35/283): fontawesome-fonts-4.7.0-13.el9.noarch.rpm                                                                                                           1.3 MB/s | 204 kB     00:00    
(36/283): ecj-4.20-17.el9.noarch.rpm                                                                                                                          1.9 MB/s | 1.9 MB     00:00    
(37/283): fftw-libs-single-3.3.8-14.el9.x86_64.rpm                                                                                                            1.9 MB/s | 933 kB     00:00    
(38/283): fontconfig-2.14.0-2.el9_1.x86_64.rpm                                                                                                                1.3 MB/s | 274 kB     00:00    
(39/283): fribidi-1.0.10-6.el9.2.x86_64.rpm                                                                                                                   585 kB/s |  84 kB     00:00    
(40/283): fstrm-0.6.1-3.el9.x86_64.rpm                                                                                                                        197 kB/s |  27 kB     00:00    
(41/283): gdk-pixbuf2-modules-2.42.6-6.el9_8.1.x86_64.rpm                                                                                                     539 kB/s |  83 kB     00:00    
(42/283): gsm-1.0.19-6.el9.x86_64.rpm                                                                                                                         246 kB/s |  33 kB     00:00    
(43/283): gdk-pixbuf2-2.42.6-6.el9_8.1.x86_64.rpm                                                                                                             1.9 MB/s | 465 kB     00:00    
(44/283): gtk-update-icon-cache-3.24.31-11.el9.x86_64.rpm                                                                                                     223 kB/s |  32 kB     00:00    
(45/283): hicolor-icon-theme-0.17-13.el9.noarch.rpm                                                                                                           461 kB/s |  65 kB     00:00    
(46/283): gstreamer1-1.22.12-3.el9_9.1.x86_64.rpm                                                                                                             2.4 MB/s | 1.4 MB     00:00    
(47/283): httpcomponents-client-4.5.13-7.el9.noarch.rpm                                                                                                       1.8 MB/s | 655 kB     00:00    
(48/283): httpd-2.4.62-13.el9_8.9.x86_64.rpm                                                                                                                  326 kB/s |  47 kB     00:00    
(49/283): httpcomponents-core-4.4.13-11.el9.noarch.rpm                                                                                                        1.8 MB/s | 631 kB     00:00    
(50/283): httpd-filesystem-2.4.62-13.el9_8.9.noarch.rpm                                                                                                        92 kB/s |  14 kB     00:00    
(51/283): httpd-tools-2.4.62-13.el9_8.9.x86_64.rpm                                                                                                            463 kB/s |  81 kB     00:00    
(52/283): httpd-core-2.4.62-13.el9_8.9.x86_64.rpm                                                                                                             2.1 MB/s | 1.4 MB     00:00    
(53/283): idm-jss-tomcat-5.7.0-1.el9.x86_64.rpm                                                                                                               249 kB/s |  39 kB     00:00    
(54/283): gtk3-3.24.31-11.el9.x86_64.rpm                                                                                                                      2.5 MB/s | 4.8 MB     00:01    
(55/283): idm-ldapjdk-5.6.0-1.el9.noarch.rpm                                                                                                                  1.1 MB/s | 468 kB     00:00    
(56/283): idm-jss-5.7.0-1.el9.x86_64.rpm                                                                                                                      1.7 MB/s | 1.4 MB     00:00    
(57/283): idm-pki-acme-11.7.1-2.el9_9.noarch.rpm                                                                                                              1.2 MB/s | 183 kB     00:00    
(58/283): idm-pki-base-11.7.1-2.el9_9.noarch.rpm                                                                                                              1.1 MB/s | 258 kB     00:00    
(59/283): idm-pki-java-11.7.1-2.el9_9.noarch.rpm                                                                                                              2.1 MB/s | 732 kB     00:00    
(60/283): idm-pki-kra-11.7.1-2.el9_9.noarch.rpm                                                                                                               1.5 MB/s | 391 kB     00:00    
(61/283): idm-pki-ca-11.7.1-2.el9_9.noarch.rpm                                                                                                                2.4 MB/s | 2.0 MB     00:00    
(62/283): idm-pki-tools-11.7.1-2.el9_9.x86_64.rpm                                                                                                             1.7 MB/s | 916 kB     00:00    
(63/283): ipa-client-4.13.4-1.el9_9.1.x86_64.rpm                                                                                                              897 kB/s | 135 kB     00:00    
(64/283): ipa-client-common-4.13.4-1.el9_9.1.noarch.rpm                                                                                                       331 kB/s |  46 kB     00:00    
(65/283): ipa-healthcheck-core-0.19-1.el9.noarch.rpm                                                                                                          378 kB/s |  57 kB     00:00    
(66/283): ipa-common-4.13.4-1.el9_9.1.noarch.rpm                                                                                                              1.9 MB/s | 815 kB     00:00    
(67/283): ipa-selinux-4.13.4-1.el9_9.1.noarch.rpm                                                                                                             270 kB/s |  40 kB     00:00    
(68/283): idm-pki-server-11.7.1-2.el9_9.noarch.rpm                                                                                                            2.6 MB/s | 3.4 MB     00:01    
(69/283): ipa-server-4.13.4-1.el9_9.1.x86_64.rpm                                                                                                              1.2 MB/s | 413 kB     00:00    
(70/283): jakarta-activation-1.2.2-8.el9.noarch.rpm                                                                                                           537 kB/s |  77 kB     00:00    
(71/283): jakarta-annotations-1.3.5-16.el9.noarch.rpm                                                                                                         322 kB/s |  44 kB     00:00    
(72/283): java-17-openjdk-17.0.21.1.2-2.2.el9.alma.1.x86_64.rpm                                                                                               1.8 MB/s | 426 kB     00:00    
(73/283): ipa-server-common-4.13.4-1.el9_9.1.noarch.rpm                                                                                                       2.1 MB/s | 2.8 MB     00:01    
(74/283): javapackages-filesystem-6.4.0-1.el9.noarch.rpm                                                                                                       76 kB/s |  10 kB     00:00    
(75/283): javapackages-tools-6.4.0-1.el9.noarch.rpm                                                                                                           194 kB/s |  31 kB     00:00    
(76/283): jaxb-api-2.3.3-5.el9.noarch.rpm                                                                                                                     574 kB/s | 108 kB     00:00    
(77/283): jbigkit-libs-2.1-23.el9.x86_64.rpm                                                                                                                  311 kB/s |  52 kB     00:00    
(78/283): jboss-jaxrs-2.0-api-1.0.0-16.el9.noarch.rpm                                                                                                         629 kB/s | 111 kB     00:00    
(79/283): jboss-logging-3.4.1-9.el9.noarch.rpm                                                                                                                336 kB/s |  57 kB     00:00    
(80/283): java-17-openjdk-devel-17.0.21.1.2-2.2.el9.alma.1.x86_64.rpm                                                                                         2.3 MB/s | 4.7 MB     00:02    
(81/283): jboss-logging-tools-2.2.1-7.el9.noarch.rpm                                                                                                          908 kB/s | 220 kB     00:00    
(82/283): jdeparser-2.0.3-12.el9.noarch.rpm                                                                                                                   1.3 MB/s | 216 kB     00:00    
(83/283): lcms2-2.12-3.el9.x86_64.rpm                                                                                                                         1.1 MB/s | 166 kB     00:00    
(84/283): libX11-common-1.8.12-1.el9_9.1.noarch.rpm                                                                                                           960 kB/s | 144 kB     00:00    
(85/283): libX11-1.8.12-1.el9_9.1.x86_64.rpm                                                                                                                  1.9 MB/s | 647 kB     00:00    
(86/283): libXau-1.0.9-8.el9.x86_64.rpm                                                                                                                       205 kB/s |  30 kB     00:00    
(87/283): libXcomposite-0.4.5-7.el9.x86_64.rpm                                                                                                                174 kB/s |  23 kB     00:00    
(88/283): libXcursor-1.2.0-7.el9.x86_64.rpm                                                                                                                   220 kB/s |  30 kB     00:00    
(89/283): libXdamage-1.1.5-7.el9.x86_64.rpm                                                                                                                   160 kB/s |  22 kB     00:00    
(90/283): libXext-1.3.4-8.el9.x86_64.rpm                                                                                                                      287 kB/s |  39 kB     00:00    
(91/283): libXfixes-5.0.3-16.el9.x86_64.rpm                                                                                                                   141 kB/s |  19 kB     00:00    
(92/283): libXft-2.3.3-8.el9.x86_64.rpm                                                                                                                       449 kB/s |  61 kB     00:00    
(93/283): libXi-1.7.10-8.el9_9.3.x86_64.rpm                                                                                                                   287 kB/s |  39 kB     00:00    
(94/283): libXinerama-1.1.4-10.el9.x86_64.rpm                                                                                                                 107 kB/s |  14 kB     00:00    
(95/283): libXrandr-1.5.2-8.el9.x86_64.rpm                                                                                                                    203 kB/s |  27 kB     00:00    
(96/283): libXrender-0.9.10-17.el9_9.1.x86_64.rpm                                                                                                             192 kB/s |  26 kB     00:00    
(97/283): libXtst-1.2.3-16.el9_9.1.x86_64.rpm                                                                                                                 149 kB/s |  20 kB     00:00    
(98/283): libasyncns-0.8-22.el9.x86_64.rpm                                                                                                                    220 kB/s |  29 kB     00:00    
(99/283): libcanberra-0.30-27.el9.x86_64.rpm                                                                                                                  594 kB/s |  85 kB     00:00    
(100/283): libcanberra-gtk3-0.30-27.el9.x86_64.rpm                                                                                                            213 kB/s |  31 kB     00:00    
(101/283): libdb-utils-5.3.28-57.el9_6.x86_64.rpm                                                                                                             899 kB/s | 137 kB     00:00    
(102/283): libepoxy-1.5.5-4.el9.x86_64.rpm                                                                                                                    1.4 MB/s | 242 kB     00:00    
(103/283): libfontenc-1.1.3-17.el9.x86_64.rpm                                                                                                                 220 kB/s |  30 kB     00:00    
(104/283): libjose-14-1.el9.x86_64.rpm                                                                                                                        436 kB/s |  63 kB     00:00    
(105/283): libjpeg-turbo-2.0.90-7.el9.x86_64.rpm                                                                                                              1.1 MB/s | 174 kB     00:00    
(106/283): libldac-2.0.2.3-10.el9.x86_64.rpm                                                                                                                  293 kB/s |  40 kB     00:00    
(107/283): libmaxminddb-1.5.2-4.el9.x86_64.rpm                                                                                                                232 kB/s |  32 kB     00:00    
(108/283): libnsl2-2.0.0-1.el9.x86_64.rpm                                                                                                                     217 kB/s |  30 kB     00:00    
(109/283): libogg-1.3.4-6.el9.x86_64.rpm                                                                                                                      240 kB/s |  32 kB     00:00    
(110/283): libproxy-webkitgtk4-0.4.15-35.el9.x86_64.rpm                                                                                                       150 kB/s |  20 kB     00:00    
(111/283): libsbc-1.4-10.el9.x86_64.rpm                                                                                                                       311 kB/s |  43 kB     00:00    
(112/283): libsndfile-1.0.31-10.el9.x86_64.rpm                                                                                                                1.3 MB/s | 205 kB     00:00    
(113/283): libstemmer-0-18.585svn.el9.x86_64.rpm                                                                                                              568 kB/s |  82 kB     00:00    
(114/283): libsoup-2.72.0-17.el9_9.6.x86_64.rpm                                                                                                               1.7 MB/s | 391 kB     00:00    
(115/283): libtiff-4.4.0-18.el9_8.1.x86_64.rpm                                                                                                                1.2 MB/s | 196 kB     00:00    
(116/283): libtracker-sparql-3.1.2-3.el9_1.x86_64.rpm                                                                                                         1.2 MB/s | 316 kB     00:00    
(117/283): libuv-1.42.0-2.el9_4.x86_64.rpm                                                                                                                    941 kB/s | 146 kB     00:00    
(118/283): libvorbis-1.3.7-5.el9.x86_64.rpm                                                                                                                   1.1 MB/s | 192 kB     00:00    
(119/283): libwayland-client-1.21.0-1.el9.x86_64.rpm                                                                                                          231 kB/s |  32 kB     00:00    
(120/283): libwayland-cursor-1.21.0-1.el9.x86_64.rpm                                                                                                          139 kB/s |  18 kB     00:00    
(121/283): libwayland-egl-1.21.0-1.el9.x86_64.rpm                                                                                                              89 kB/s |  12 kB     00:00    
(122/283): libwebp-1.2.0-8.el9_3.x86_64.rpm                                                                                                                   1.0 MB/s | 276 kB     00:00    
(123/283): libxkbcommon-1.0.3-4.el9.x86_64.rpm                                                                                                                868 kB/s | 132 kB     00:00    
(124/283): libxslt-1.1.34-16.el9.x86_64.rpm                                                                                                                   1.5 MB/s | 240 kB     00:00    
(125/283): lua-5.4.4-4.el9.x86_64.rpm                                                                                                                         1.1 MB/s | 187 kB     00:00    
(126/283): libxcb-1.13.1-9.el9.x86_64.rpm                                                                                                                     259 kB/s | 225 kB     00:00    
(127/283): lua-posix-35.0-8.el9.x86_64.rpm                                                                                                                    868 kB/s | 131 kB     00:00    
(128/283): mod_auth_gssapi-1.6.3-7.el9.x86_64.rpm                                                                                                             498 kB/s |  73 kB     00:00    
(129/283): mkfontscale-1.2.1-3.el9.x86_64.rpm                                                                                                                 153 kB/s |  31 kB     00:00    
(130/283): mod_http2-2.0.26-7.el9_9.1.x86_64.rpm                                                                                                              1.0 MB/s | 164 kB     00:00    
(131/283): mod_lookup_identity-1.0.0-15.el9.x86_64.rpm                                                                                                        198 kB/s |  27 kB     00:00    
(132/283): mod_lua-2.4.62-13.el9_8.9.x86_64.rpm                                                                                                               435 kB/s |  61 kB     00:00    
(133/283): mod_session-2.4.62-13.el9_8.9.x86_64.rpm                                                                                                           354 kB/s |  48 kB     00:00    
(134/283): mod_ssl-2.4.62-13.el9_8.9.x86_64.rpm                                                                                                               763 kB/s | 112 kB     00:00    
(135/283): nspr-4.39.0-5.el9_6.x86_64.rpm                                                                                                                     640 kB/s | 134 kB     00:00    
(136/283): nss-3.124.0-5.el9_6.x86_64.rpm                                                                                                                     2.1 MB/s | 726 kB     00:00    
(137/283): nss-softokn-3.124.0-5.el9_6.x86_64.rpm                                                                                                             1.4 MB/s | 411 kB     00:00    
(138/283): nss-sysinit-3.124.0-5.el9_6.x86_64.rpm                                                                                                             137 kB/s |  18 kB     00:00    
(139/283): nss-softokn-freebl-3.124.0-5.el9_6.x86_64.rpm                                                                                                      1.4 MB/s | 381 kB     00:00    
(140/283): nss-util-3.124.0-5.el9_6.x86_64.rpm                                                                                                                597 kB/s |  90 kB     00:00    
(141/283): nss-tools-3.124.0-5.el9_6.x86_64.rpm                                                                                                               1.6 MB/s | 434 kB     00:00    
(142/283): oddjob-0.34.7-7.el9.x86_64.rpm                                                                                                                     455 kB/s |  63 kB     00:00    
(143/283): oddjob-mkhomedir-0.34.7-7.el9.x86_64.rpm                                                                                                           192 kB/s |  26 kB     00:00    
(144/283): openssl-perl-3.5.9-1.el9_9.x86_64.rpm                                                                                                              188 kB/s |  29 kB     00:00    
(145/283): open-sans-fonts-1.10-16.el9.noarch.rpm                                                                                                             1.8 MB/s | 471 kB     00:00    
(146/283): opus-1.3.1-10.el9.x86_64.rpm                                                                                                                       1.2 MB/s | 199 kB     00:00    
(147/283): pipewire-1.4.11-1.1.el9_9.x86_64.rpm                                                                                                               830 kB/s | 124 kB     00:00    
(148/283): pango-1.48.7-4.el9.x86_64.rpm                                                                                                                      1.1 MB/s | 299 kB     00:00    
(149/283): pipewire-alsa-1.4.11-1.1.el9_9.x86_64.rpm                                                                                                          464 kB/s |  66 kB     00:00    
(150/283): pipewire-jack-audio-connection-kit-1.4.11-1.1.el9_9.x86_64.rpm                                                                                      59 kB/s | 7.6 kB     00:00    
(151/283): pipewire-jack-audio-connection-kit-libs-1.4.11-1.1.el9_9.x86_64.rpm                                                                                996 kB/s | 151 kB     00:00    
(152/283): pipewire-pulseaudio-1.4.11-1.1.el9_9.x86_64.rpm                                                                                                    1.3 MB/s | 203 kB     00:00    
(153/283): pixman-0.40.0-6.el9_3.x86_64.rpm                                                                                                                   968 kB/s | 268 kB     00:00    
(154/283): pki-jackson-annotations-2.21-1.el9_8.noarch.rpm                                                                                                    467 kB/s |  83 kB     00:00    
(155/283): pipewire-libs-1.4.11-1.1.el9_9.x86_64.rpm                                                                                                          2.3 MB/s | 2.4 MB     00:01    
(156/283): pki-jackson-core-2.21.6-1.el9_9.1.noarch.rpm                                                                                                       1.3 MB/s | 462 kB     00:00    
(157/283): pki-jackson-jaxrs-json-provider-2.21.6-1.el9_9.noarch.rpm                                                                                          143 kB/s |  21 kB     00:00    
(158/283): pki-jackson-jaxrs-providers-2.21.6-1.el9_9.noarch.rpm                                                                                              307 kB/s |  47 kB     00:00    
(159/283): pki-jackson-module-jaxb-annotations-2.21.6-1.el9_9.noarch.rpm                                                                                      294 kB/s |  47 kB     00:00    
(160/283): pki-jackson-databind-2.21.6-1.el9_9.1.noarch.rpm                                                                                                   2.3 MB/s | 1.6 MB     00:00    
(161/283): pki-resteasy-client-3.0.26-20.el9_9.1.noarch.rpm                                                                                                   769 kB/s | 161 kB     00:00    
(162/283): pki-resteasy-jackson2-provider-3.0.26-20.el9_9.1.noarch.rpm                                                                                        180 kB/s |  27 kB     00:00    
(163/283): pki-resteasy-servlet-initializer-3.0.26-20.el9_9.1.noarch.rpm                                                                                      142 kB/s |  21 kB     00:00    
(164/283): pki-resteasy-core-3.0.26-20.el9_9.1.noarch.rpm                                                                                                     1.9 MB/s | 805 kB     00:00    
(165/283): policycoreutils-python-utils-3.6-9.el9.noarch.rpm                                                                                                  490 kB/s |  70 kB     00:00    
(166/283): publicsuffix-list-20210518-3.el9.noarch.rpm                                                                                                        565 kB/s |  82 kB     00:00    
(167/283): python3-argcomplete-1.12.0-5.el9.noarch.rpm                                                                                                        425 kB/s |  61 kB     00:00    
(168/283): pulseaudio-libs-15.0-3.el9.x86_64.rpm                                                                                                              1.9 MB/s | 664 kB     00:00    
(169/283): python3-augeas-0.5.0-25.el9.noarch.rpm                                                                                                             207 kB/s |  27 kB     00:00    
(170/283): python3-idm-pki-11.7.1-2.el9_9.noarch.rpm                                                                                                          1.0 MB/s | 163 kB     00:00    
(171/283): python3-gssapi-1.6.9-5.el9.x86_64.rpm                                                                                                              1.8 MB/s | 457 kB     00:00    
(172/283): python3-ipaclient-4.13.4-1.el9_9.1.noarch.rpm                                                                                                      1.5 MB/s | 502 kB     00:00    
(173/283): python3-ipalib-4.13.4-1.el9_9.1.noarch.rpm                                                                                                         1.5 MB/s | 613 kB     00:00    
(174/283): python3-jwcrypto-1.6.1-1.el9_9.noarch.rpm                                                                                                          611 kB/s | 108 kB     00:00    
(175/283): python3-kdcproxy-1.1.0-1.el9.noarch.rpm                                                                                                            219 kB/s |  37 kB     00:00    
(176/283): python3-ldap-3.4.7-1.el9.x86_64.rpm                                                                                                                1.0 MB/s | 215 kB     00:00    
(177/283): python3-ipaserver-4.13.4-1.el9_9.1.noarch.rpm                                                                                                      2.0 MB/s | 1.4 MB     00:00    
(178/283): python3-lib389-2.9.0-5.el9_9.noarch.rpm                                                                                                            1.7 MB/s | 993 kB     00:00    
(179/283): python3-lxml-4.6.5-3.el9_8.1.x86_64.rpm                                                                                                            1.8 MB/s | 1.2 MB     00:00    
(180/283): python3-mod_wsgi-4.7.1-12.el9_6.x86_64.rpm                                                                                                         1.6 MB/s | 930 kB     00:00    
(181/283): python3-psutil-5.8.0-12.el9.x86_64.rpm                                                                                                             995 kB/s | 205 kB     00:00    
(182/283): python3-pyasn1-0.6.4-1.el9.noarch.rpm                                                                                                              746 kB/s | 137 kB     00:00    
(183/283): python3-netaddr-0.10.1-3.el9.noarch.rpm                                                                                                            1.8 MB/s | 1.5 MB     00:00    
(184/283): python3-pyasn1-modules-0.6.4-1.el9.noarch.rpm                                                                                                      1.4 MB/s | 248 kB     00:00    
(185/283): python3-pyusb-1.0.2-13.el9.noarch.rpm                                                                                                              580 kB/s |  83 kB     00:00    
(186/283): python3-qrcode-8.0-2.el9.noarch.rpm                                                                                                                633 kB/s |  93 kB     00:00    
(187/283): python3-yubico-1.3.3-7.el9.noarch.rpm                                                                                                              435 kB/s |  60 kB     00:00    
(188/283): rtkit-0.11-29.el9.x86_64.rpm                                                                                                                       378 kB/s |  55 kB     00:00    
(189/283): slapi-nis-0.60.0-5.el9_3.x86_64.rpm                                                                                                                948 kB/s | 145 kB     00:00    
(190/283): slf4j-1.7.30-16.el9.noarch.rpm                                                                                                                     475 kB/s |  68 kB     00:00    
(191/283): slf4j-jdk14-1.7.30-16.el9.noarch.rpm                                                                                                               118 kB/s |  16 kB     00:00    
(192/283): softhsm-2.6.1-11.el9.x86_64.rpm                                                                                                                    1.6 MB/s | 442 kB     00:00    
(193/283): sound-theme-freedesktop-0.8-17.el9.noarch.rpm                                                                                                      1.4 MB/s | 377 kB     00:00    
(194/283): sscg-4.0.3-2.el9.x86_64.rpm                                                                                                                        349 kB/s |  49 kB     00:00    
(195/283): sssd-idp-2.9.9-3.el9.x86_64.rpm                                                                                                                    283 kB/s |  38 kB     00:00    
(196/283): tomcat-9.0.121-3.el9_9.noarch.rpm                                                                                                                  654 kB/s |  95 kB     00:00    
(197/283): tomcat-el-3.0-api-9.0.121-3.el9_9.noarch.rpm                                                                                                       738 kB/s | 108 kB     00:00    
(198/283): tomcat-jsp-2.3-api-9.0.121-3.el9_9.noarch.rpm                                                                                                      528 kB/s |  76 kB     00:00    
(199/283): java-17-openjdk-headless-17.0.21.1.2-2.2.el9.alma.1.x86_64.rpm                                                                                     2.8 MB/s |  44 MB     00:15    
(200/283): tomcat-servlet-4.0-api-9.0.121-3.el9_9.noarch.rpm                                                                                                  220 kB/s | 287 kB     00:01    
(201/283): ttmkfdir-3.0.9-65.el9.x86_64.rpm                                                                                                                   269 kB/s |  52 kB     00:00    
(202/283): tzdata-java-2026f-1.el9_9.noarch.rpm                                                                                                               670 kB/s | 145 kB     00:00    
(203/283): tracker-3.1.2-3.el9_1.x86_64.rpm                                                                                                                   1.1 MB/s | 538 kB     00:00    
(204/283): webrtc-audio-processing-0.3.1-8.el9.x86_64.rpm                                                                                                     1.4 MB/s | 304 kB     00:00    
(205/283): wireplumber-0.5.12-1.el9.x86_64.rpm                                                                                                                732 kB/s | 105 kB     00:00    
(206/283): wireplumber-libs-0.5.12-1.el9.x86_64.rpm                                                                                                           1.2 MB/s | 423 kB     00:00    
(207/283): tomcat-lib-9.0.121-3.el9_9.noarch.rpm                                                                                                              1.9 MB/s | 6.1 MB     00:03    
(208/283): xkeyboard-config-2.33-2.el9.noarch.rpm                                                                                                             1.2 MB/s | 783 kB     00:00    
(209/283): xml-common-0.6.3-58.el9.noarch.rpm                                                                                                                 226 kB/s |  31 kB     00:00    
(210/283): xml-commons-apis-1.4.01-39.el9.noarch.rpm                                                                                                          1.4 MB/s | 229 kB     00:00    
(211/283): xml-commons-resolver-1.2-42.el9.noarch.rpm                                                                                                         738 kB/s | 108 kB     00:00    
(212/283): xorg-x11-fonts-Type1-7.5-33.el9.noarch.rpm                                                                                                         1.8 MB/s | 499 kB     00:00    
(213/283): adobe-source-code-pro-fonts-2.030.1.050-12.el9.1.noarch.rpm                                                                                        2.0 MB/s | 831 kB     00:00    
(214/283): autofs-5.1.7-68.el9.x86_64.rpm                                                                                                                     1.4 MB/s | 364 kB     00:00    
(215/283): bluez-libs-5.87+1.git30db66dc971b-1.el9_8.x86_64.rpm                                                                                               570 kB/s |  82 kB     00:00    
(216/283): bash-completion-2.11-5.el9.noarch.rpm                                                                                                              1.3 MB/s | 291 kB     00:00    
(217/283): cyrus-sasl-gssapi-2.1.27-22.el9.x86_64.rpm                                                                                                         174 kB/s |  24 kB     00:00    
(218/283): cups-libs-2.3.3op2-39.el9_8.x86_64.rpm                                                                                                             1.0 MB/s | 261 kB     00:00    
(219/283): cyrus-sasl-plain-2.1.27-22.el9.x86_64.rpm                                                                                                          157 kB/s |  21 kB     00:00    
(220/283): dbus-tools-1.12.20-10.el9.x86_64.rpm                                                                                                               365 kB/s |  50 kB     00:00    
(221/283): freetype-2.10.4-10.el9_5.x86_64.rpm                                                                                                                1.6 MB/s | 385 kB     00:00    
(222/283): glib-networking-2.68.3-3.el9_9.1.x86_64.rpm                                                                                                        1.0 MB/s | 167 kB     00:00    
(223/283): graphite2-1.3.14-9.el9.x86_64.rpm                                                                                                                  653 kB/s |  94 kB     00:00    
(224/283): gsettings-desktop-schemas-40.0-8.el9_7.x86_64.rpm                                                                                                  2.0 MB/s | 665 kB     00:00    
(225/283): harfbuzz-2.7.4-10.el9.x86_64.rpm                                                                                                                   2.1 MB/s | 623 kB     00:00    
(226/283): webkit2gtk3-jsc-2.54.3-1.el9_9.x86_64.rpm                                                                                                          2.6 MB/s | 9.1 MB     00:03    
(227/283): krb5-pkinit-1.21.1-10.el9_9.2.x86_64.rpm                                                                                                           167 kB/s |  61 kB     00:00    
(228/283): krb5-server-1.21.1-10.el9_9.2.x86_64.rpm                                                                                                           1.0 MB/s | 295 kB     00:00    
(229/283): libgusb-0.3.8-2.el9.x86_64.rpm                                                                                                                     325 kB/s |  50 kB     00:00    
(230/283): libipa_hbac-2.9.9-3.el9.x86_64.rpm                                                                                                                 221 kB/s |  32 kB     00:00    
(231/283): krb5-workstation-1.21.1-10.el9_9.2.x86_64.rpm                                                                                                      2.0 MB/s | 498 kB     00:00    
(232/283): libkadm5-1.21.1-10.el9_9.2.x86_64.rpm                                                                                                              538 kB/s |  78 kB     00:00    
(233/283): libpng-1.6.37-17.el9.x86_64.rpm                                                                                                                    769 kB/s | 116 kB     00:00    
(234/283): libproxy-0.4.15-35.el9.x86_64.rpm                                                                                                                  480 kB/s |  73 kB     00:00    
(235/283): libsss_autofs-2.9.9-3.el9.x86_64.rpm                                                                                                               242 kB/s |  35 kB     00:00    
(236/283): lksctp-tools-1.0.19-3.el9_4.x86_64.rpm                                                                                                             667 kB/s |  96 kB     00:00    
(237/283): mailcap-2.1.49-5.el9.noarch.rpm                                                                                                                    235 kB/s |  32 kB     00:00    
(238/283): openldap-clients-2.6.13-1.el9.x86_64.rpm                                                                                                           1.1 MB/s | 173 kB     00:00    
(239/283): python3-cffi-1.14.5-5.el9.x86_64.rpm                                                                                                               1.1 MB/s | 241 kB     00:00    
(240/283): python3-decorator-4.4.2-6.el9.noarch.rpm                                                                                                           198 kB/s |  27 kB     00:00    
(241/283): python3-libipa_hbac-2.9.9-3.el9.x86_64.rpm                                                                                                         192 kB/s |  26 kB     00:00    
(242/283): python3-dns-2.6.1-3.el9.noarch.rpm                                                                                                                 1.4 MB/s | 407 kB     00:00    
(243/283): python3-cryptography-36.0.1-5.el9_6.x86_64.rpm                                                                                                     2.4 MB/s | 1.2 MB     00:00    
(244/283): python3-ply-3.11-14.el9.noarch.rpm                                                                                                                 704 kB/s | 103 kB     00:00    
(245/283): python3-pycparser-2.20-6.el9.noarch.rpm                                                                                                            811 kB/s | 124 kB     00:00    
(246/283): python3-sss-2.9.9-3.el9.x86_64.rpm                                                                                                                 200 kB/s |  28 kB     00:00    
(247/283): python3-sss-murmur-2.9.9-3.el9.x86_64.rpm                                                                                                          116 kB/s |  16 kB     00:00    
(248/283): python3-sssdconfig-2.9.9-3.el9.noarch.rpm                                                                                                          421 kB/s |  58 kB     00:00    
(249/283): sssd-common-pac-2.9.9-3.el9.x86_64.rpm                                                                                                             570 kB/s |  93 kB     00:00    
(250/283): samba-core-libs-4.24.5-2.el9.x86_64.rpm                                                                                                            1.7 MB/s | 486 kB     00:00    
(251/283): sssd-dbus-2.9.9-3.el9.x86_64.rpm                                                                                                                   872 kB/s | 132 kB     00:00    
(252/283): sssd-krb5-2.9.9-3.el9.x86_64.rpm                                                                                                                   476 kB/s |  69 kB     00:00    
(253/283): sssd-ipa-2.9.9-3.el9.x86_64.rpm                                                                                                                    1.2 MB/s | 286 kB     00:00    
(254/283): samba-ndr-libs-4.24.5-2.el9.x86_64.rpm                                                                                                             1.9 MB/s | 1.2 MB     00:00    
(255/283): sssd-krb5-common-2.9.9-3.el9.x86_64.rpm                                                                                                            635 kB/s |  92 kB     00:00    
(256/283): sssd-passkey-2.9.9-3.el9.x86_64.rpm                                                                                                                320 kB/s |  44 kB     00:00    
(257/283): sssd-tools-2.9.9-3.el9.x86_64.rpm                                                                                                                  1.0 MB/s | 160 kB     00:00    
(258/283): words-3.0-39.el9.noarch.rpm                                                                                                                        2.1 MB/s | 1.2 MB     00:00    
(259/283): dbus-libs-1.12.20-10.el9.x86_64.rpm                                                                                                                801 kB/s | 151 kB     00:00    
(260/283): python3-policycoreutils-3.6-9.el9.noarch.rpm                                                                                                       2.0 MB/s | 2.0 MB     00:01    
(261/283): krb5-libs-1.21.1-10.el9_9.2.x86_64.rpm                                                                                                             1.7 MB/s | 759 kB     00:00    
(262/283): libldb-4.24.5-2.el9.x86_64.rpm                                                                                                                     1.0 MB/s | 181 kB     00:00    
(263/283): libsss_certmap-2.9.9-3.el9.x86_64.rpm                                                                                                              622 kB/s |  87 kB     00:00    
(264/283): libsss_idmap-2.9.9-3.el9.x86_64.rpm                                                                                                                281 kB/s |  38 kB     00:00    
(265/283): openssl-devel-3.5.9-1.el9_9.x86_64.rpm                                                                                                             2.2 MB/s | 3.5 MB     00:01    
(266/283): libsss_sudo-2.9.9-3.el9.x86_64.rpm                                                                                                                 194 kB/s |  31 kB     00:00    
(267/283): libsss_nss_idmap-2.9.9-3.el9.x86_64.rpm                                                                                                            218 kB/s |  42 kB     00:00    
(268/283): libtalloc-2.4.4-1.el9.x86_64.rpm                                                                                                                   240 kB/s |  33 kB     00:00    
(269/283): libtdb-1.4.15-1.el9.x86_64.rpm                                                                                                                     385 kB/s |  53 kB     00:00    
(270/283): libwbclient-4.24.5-2.el9.x86_64.rpm                                                                                                                318 kB/s |  43 kB     00:00    
(271/283): openldap-2.6.13-1.el9.x86_64.rpm                                                                                                                   1.0 MB/s | 266 kB     00:00    
(272/283): openssl-3.5.9-1.el9_9.x86_64.rpm                                                                                                                   2.5 MB/s | 1.4 MB     00:00    
(273/283): openssl-fips-provider-3.5.9-1.el9_9.x86_64.rpm                                                                                                     1.2 MB/s | 816 kB     00:00    
(274/283): policycoreutils-3.6-9.el9.x86_64.rpm                                                                                                               1.3 MB/s | 205 kB     00:00    
(275/283): samba-common-4.24.5-2.el9.noarch.rpm                                                                                                               1.1 MB/s | 180 kB     00:00    
(276/283): selinux-policy-38.1.86-1.el9.noarch.rpm                                                                                                            301 kB/s |  41 kB     00:00    
(277/283): openssl-libs-3.5.9-1.el9_9.x86_64.rpm                                                                                                              2.3 MB/s | 2.3 MB     00:00    
(278/283): sssd-client-2.9.9-3.el9.x86_64.rpm                                                                                                                 851 kB/s | 152 kB     00:00    
(279/283): samba-client-libs-4.24.5-2.el9.x86_64.rpm                                                                                                          2.2 MB/s | 3.1 MB     00:01    
(280/283): sssd-kcm-2.9.9-3.el9.x86_64.rpm                                                                                                                    714 kB/s | 106 kB     00:00    
(281/283): sssd-common-2.9.9-3.el9.x86_64.rpm                                                                                                                 1.7 MB/s | 1.6 MB     00:00    
(282/283): sssd-nfs-idmap-2.9.9-3.el9.x86_64.rpm                                                                                                              261 kB/s |  36 kB     00:00    
(283/283): selinux-policy-targeted-38.1.86-1.el9.noarch.rpm                                                                                                   2.6 MB/s | 6.6 MB     00:02    
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                         4.7 MB/s | 180 MB     00:38     
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Running scriptlet: selinux-policy-targeted-38.1.86-1.el9.noarch                                                                                                                         1/1 
  Running scriptlet: copy-jdk-configs-4.0-3.el9.noarch                                                                                                                                    1/1 
  Running scriptlet: java-17-openjdk-headless-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                         1/1 
  Preparing        :                                                                                                                                                                      1/1 
  Installing       : javapackages-filesystem-6.4.0-1.el9.noarch                                                                                                                         1/309 
  Upgrading        : libtalloc-2.4.4-1.el9.x86_64                                                                                                                                       2/309 
  Upgrading        : dbus-libs-1:1.12.20-10.el9.x86_64                                                                                                                                  3/309 
  Upgrading        : libtdb-1.4.15-1.el9.x86_64                                                                                                                                         4/309 
  Installing       : nspr-4.39.0-5.el9_6.x86_64                                                                                                                                         5/309 
  Installing       : nss-util-3.124.0-5.el9_6.x86_64                                                                                                                                    6/309 
  Upgrading        : libldb-4.24.5-2.el9.x86_64                                                                                                                                         7/309 
  Upgrading        : policycoreutils-3.6-9.el9.x86_64                                                                                                                                   8/309 
  Running scriptlet: policycoreutils-3.6-9.el9.x86_64                                                                                                                                   8/309 
  Installing       : tomcat-servlet-4.0-api-1:9.0.121-3.el9_9.noarch                                                                                                                    9/309 
  Running scriptlet: tomcat-servlet-4.0-api-1:9.0.121-3.el9_9.noarch                                                                                                                    9/309 
  Installing       : python3-pyasn1-0.6.4-1.el9.noarch                                                                                                                                 10/309 
  Installing       : pki-jackson-core-2.21.6-1.el9_9.1.noarch                                                                                                                          11/309 
  Upgrading        : selinux-policy-38.1.86-1.el9.noarch                                                                                                                               12/309 
  Running scriptlet: selinux-policy-38.1.86-1.el9.noarch                                                                                                                               12/309 
  Running scriptlet: selinux-policy-targeted-38.1.86-1.el9.noarch                                                                                                                      13/309 
  Upgrading        : selinux-policy-targeted-38.1.86-1.el9.noarch                                                                                                                      13/309 
  Running scriptlet: selinux-policy-targeted-38.1.86-1.el9.noarch                                                                                                                      13/309 
  Installing       : pki-jackson-annotations-2.21-1.el9_8.noarch                                                                                                                       14/309 
  Installing       : pki-jackson-databind-2.21.6-1.el9_9.1.noarch                                                                                                                      15/309 
  Installing       : slf4j-1.7.30-16.el9.noarch                                                                                                                                        16/309 
  Upgrading        : libsss_idmap-2.9.9-3.el9.x86_64                                                                                                                                   17/309 
  Installing       : python3-dns-2.6.1-3.el9.noarch                                                                                                                                    18/309 
  Installing       : libpng-2:1.6.37-17.el9.x86_64                                                                                                                                     19/309 
  Installing       : alsa-lib-1.2.16.1-1.el9.x86_64                                                                                                                                    20/309 
  Installing       : slf4j-jdk14-1.7.30-16.el9.noarch                                                                                                                                  21/309 
  Installing       : python3-pyasn1-modules-0.6.4-1.el9.noarch                                                                                                                         22/309 
  Installing       : jakarta-activation-1.2.2-8.el9.noarch                                                                                                                             23/309 
  Installing       : javapackages-tools-6.4.0-1.el9.noarch                                                                                                                             24/309 
  Running scriptlet: samba-common-4.24.5-2.el9.noarch                                                                                                                                  25/309 
  Upgrading        : samba-common-4.24.5-2.el9.noarch                                                                                                                                  25/309 
  Running scriptlet: samba-common-4.24.5-2.el9.noarch                                                                                                                                  25/309 
  Installing       : samba-core-libs-4.24.5-2.el9.x86_64                                                                                                                               26/309 
  Installing       : samba-ndr-libs-4.24.5-2.el9.x86_64                                                                                                                                27/309 
  Upgrading        : libsss_nss_idmap-2.9.9-3.el9.x86_64                                                                                                                               28/309 
  Installing       : python3-sssdconfig-2.9.9-3.el9.noarch                                                                                                                             29/309 
  Installing       : libogg-2:1.3.4-6.el9.x86_64                                                                                                                                       30/309 
  Installing       : libvorbis-1:1.3.7-5.el9.x86_64                                                                                                                                    31/309 
  Installing       : ipa-client-common-4.13.4-1.el9_9.1.noarch                                                                                                                         32/309 
  Installing       : augeas-libs-1.14.1-3.el9.x86_64                                                                                                                                   33/309 
  Installing       : atk-2.36.0-5.el9.x86_64                                                                                                                                           34/309 
  Installing       : apr-1.7.0-12.el9_3.x86_64                                                                                                                                         35/309 
  Installing       : python3-augeas-0.5.0-25.el9.noarch                                                                                                                                36/309 
  Installing       : pki-jackson-jaxrs-providers-2.21.6-1.el9_9.noarch                                                                                                                 37/309 
  Upgrading        : python3-policycoreutils-3.6-9.el9.noarch                                                                                                                          38/309 
  Installing       : policycoreutils-python-utils-3.6-9.el9.noarch                                                                                                                     39/309 
  Installing       : oddjob-0.34.7-7.el9.x86_64                                                                                                                                        40/309 
  Running scriptlet: oddjob-0.34.7-7.el9.x86_64                                                                                                                                        40/309 
  Installing       : dbus-tools-1:1.12.20-10.el9.x86_64                                                                                                                                41/309 
  Installing       : apache-commons-codec-1.15-10.el9.noarch                                                                                                                           42/309 
  Installing       : apache-commons-io-1:2.8.0-12.el9.noarch                                                                                                                           43/309 
  Installing       : apache-commons-lang3-3.12.0-10.el9.noarch                                                                                                                         44/309 
  Installing       : httpcomponents-core-4.4.13-11.el9.noarch                                                                                                                          45/309 
  Installing       : jakarta-annotations-1.3.5-16.el9.noarch                                                                                                                           46/309 
  Installing       : tomcat-el-3.0-api-1:9.0.121-3.el9_9.noarch                                                                                                                        47/309 
  Running scriptlet: tomcat-el-3.0-api-1:9.0.121-3.el9_9.noarch                                                                                                                        47/309 
  Upgrading        : libsss_sudo-2.9.9-3.el9.x86_64                                                                                                                                    48/309 
  Installing       : libsss_autofs-2.9.9-3.el9.x86_64                                                                                                                                  49/309 
  Installing       : libproxy-0.4.15-35.el9.x86_64                                                                                                                                     50/309 
  Installing       : libipa_hbac-2.9.9-3.el9.x86_64                                                                                                                                    51/309 
  Installing       : python3-qrcode-8.0-2.el9.noarch                                                                                                                                   52/309 
  Installing       : python3-pyusb-1.0.2-13.el9.noarch                                                                                                                                 53/309 
  Installing       : python3-psutil-5.8.0-12.el9.x86_64                                                                                                                                54/309 
  Installing       : python3-netaddr-0.10.1-3.el9.noarch                                                                                                                               55/309 
  Installing       : python3-argcomplete-1.12.0-5.el9.noarch                                                                                                                           56/309 
  Installing       : pixman-0.40.0-6.el9_3.x86_64                                                                                                                                      57/309 
  Installing       : opus-1.3.1-10.el9.x86_64                                                                                                                                          58/309 
  Installing       : libwayland-client-1.21.0-1.el9.x86_64                                                                                                                             59/309 
  Installing       : libstemmer-0-18.585svn.el9.x86_64                                                                                                                                 60/309 
  Installing       : libjpeg-turbo-2.0.90-7.el9.x86_64                                                                                                                                 61/309 
  Installing       : gdk-pixbuf2-2.42.6-6.el9_8.1.x86_64                                                                                                                               62/309 
  Running scriptlet: httpd-filesystem-2.4.62-13.el9_8.9.noarch                                                                                                                         63/309 
  Installing       : httpd-filesystem-2.4.62-13.el9_8.9.noarch                                                                                                                         63/309 
  Installing       : fribidi-1.0.10-6.el9.2.x86_64                                                                                                                                     64/309 
  Installing       : gtk-update-icon-cache-3.24.31-11.el9.x86_64                                                                                                                       65/309 
  Installing       : libwayland-cursor-1.21.0-1.el9.x86_64                                                                                                                             66/309 
  Installing       : python3-yubico-1.3.3-7.el9.noarch                                                                                                                                 67/309 
  Installing       : python3-libipa_hbac-2.9.9-3.el9.x86_64                                                                                                                            68/309 
  Installing       : tomcat-jsp-2.3-api-1:9.0.121-3.el9_9.noarch                                                                                                                       69/309 
  Running scriptlet: tomcat-jsp-2.3-api-1:9.0.121-3.el9_9.noarch                                                                                                                       69/309 
  Installing       : oddjob-mkhomedir-0.34.7-7.el9.x86_64                                                                                                                              70/309 
  Running scriptlet: oddjob-mkhomedir-0.34.7-7.el9.x86_64                                                                                                                              70/309 
  Running scriptlet: ipa-selinux-4.13.4-1.el9_9.1.noarch                                                                                                                               71/309 
  Installing       : ipa-selinux-4.13.4-1.el9_9.1.noarch                                                                                                                               71/309 
  Running scriptlet: ipa-selinux-4.13.4-1.el9_9.1.noarch                                                                                                                               71/309 
  Installing       : ipa-common-4.13.4-1.el9_9.1.noarch                                                                                                                                72/309 
  Installing       : flac-libs-1.3.3-10.el9_2.1.x86_64                                                                                                                                 73/309 
  Installing       : xml-commons-resolver-1.2-42.el9.noarch                                                                                                                            74/309 
  Installing       : python3-kdcproxy-1.1.0-1.el9.noarch                                                                                                                               75/309 
  Installing       : nss-softokn-freebl-3.124.0-5.el9_6.x86_64                                                                                                                         76/309 
  Installing       : nss-softokn-3.124.0-5.el9_6.x86_64                                                                                                                                77/309 
  Installing       : nss-3.124.0-5.el9_6.x86_64                                                                                                                                        78/309 
  Running scriptlet: nss-3.124.0-5.el9_6.x86_64                                                                                                                                        78/309 
  Installing       : nss-sysinit-3.124.0-5.el9_6.x86_64                                                                                                                                79/309 
  Installing       : nss-tools-3.124.0-5.el9_6.x86_64                                                                                                                                  80/309 
  Running scriptlet: rtkit-0.11-29.el9.x86_64                                                                                                                                          81/309 
  Installing       : rtkit-0.11-29.el9.x86_64                                                                                                                                          81/309 
  Running scriptlet: rtkit-0.11-29.el9.x86_64                                                                                                                                          81/309 
Created symlink /etc/systemd/system/graphical.target.wants/rtkit-daemon.service → /usr/lib/systemd/system/rtkit-daemon.service.

  Installing       : apache-commons-cli-1.4-20.el9.noarch                                                                                                                              82/309 
  Installing       : apache-commons-logging-1.2-33.el9.noarch                                                                                                                          83/309 
  Installing       : apache-commons-net-3.6-17.el9.noarch                                                                                                                              84/309 
  Installing       : xml-commons-apis-1.4.01-39.el9.noarch                                                                                                                             85/309 
  Upgrading        : openssl-libs-1:3.5.9-1.el9_9.x86_64                                                                                                                               86/309 
  Upgrading        : openssl-fips-provider-1:3.5.9-1.el9_9.x86_64                                                                                                                      87/309 
  Upgrading        : krb5-libs-1.21.1-10.el9_9.2.x86_64                                                                                                                                88/309 
  Upgrading        : openldap-2.6.13-1.el9.x86_64                                                                                                                                      89/309 
  Installing       : python3-ldap-3.4.7-1.el9.x86_64                                                                                                                                   90/309 
  Upgrading        : openssl-1:3.5.9-1.el9_9.x86_64                                                                                                                                    91/309 
  Installing       : openldap-clients-2.6.13-1.el9.x86_64                                                                                                                              92/309 
  Installing       : cyrus-sasl-gssapi-2.1.27-22.el9.x86_64                                                                                                                            93/309 
  Upgrading        : libsss_certmap-2.9.9-3.el9.x86_64                                                                                                                                 94/309 
  Installing       : krb5-pkinit-1.21.1-10.el9_9.2.x86_64                                                                                                                              95/309 
  Installing       : certmonger-0.79.21-1.el9.x86_64                                                                                                                                   96/309 
  Running scriptlet: certmonger-0.79.21-1.el9.x86_64                                                                                                                                   96/309 
  Installing       : cups-libs-1:2.3.3op2-39.el9_8.x86_64                                                                                                                              97/309 
  Installing       : libkadm5-1.21.1-10.el9_9.2.x86_64                                                                                                                                 98/309 
  Installing       : krb5-workstation-1.21.1-10.el9_9.2.x86_64                                                                                                                         99/309 
  Installing       : openssl-perl-1:3.5.9-1.el9_9.x86_64                                                                                                                              100/309 
  Installing       : 389-ds-base-libs-2.9.0-5.el9_9.x86_64                                                                                                                            101/309 
  Installing       : autofs-1:5.1.7-68.el9.x86_64                                                                                                                                     102/309 
  Running scriptlet: autofs-1:5.1.7-68.el9.x86_64                                                                                                                                     102/309 
  Installing       : cyrus-sasl-md5-2.1.27-22.el9.x86_64                                                                                                                              103/309 
  Installing       : cyrus-sasl-plain-2.1.27-22.el9.x86_64                                                                                                                            104/309 
  Upgrading        : sssd-client-2.9.9-3.el9.x86_64                                                                                                                                   105/309 
  Running scriptlet: sssd-client-2.9.9-3.el9.x86_64                                                                                                                                   105/309 
  Installing       : apr-util-bdb-1.6.1-23.el9_8.1.x86_64                                                                                                                             106/309 
  Installing       : apr-util-openssl-1.6.1-23.el9_8.1.x86_64                                                                                                                         107/309 
  Installing       : apr-util-1.6.1-23.el9_8.1.x86_64                                                                                                                                 108/309 
  Installing       : httpd-tools-2.4.62-13.el9_8.9.x86_64                                                                                                                             109/309 
  Installing       : libjose-14-1.el9.x86_64                                                                                                                                          110/309 
  Running scriptlet: softhsm-2.6.1-11.el9.x86_64                                                                                                                                      111/309 
Creating group 'ods' with GID 992.
Creating user 'ods' (opendnssec daemon account) with UID 992 and GID 992.

  Installing       : softhsm-2.6.1-11.el9.x86_64                                                                                                                                      111/309 
  Running scriptlet: softhsm-2.6.1-11.el9.x86_64                                                                                                                                      111/309 
  Installing       : sscg-4.0.3-2.el9.x86_64                                                                                                                                          112/309 
  Upgrading        : sssd-nfs-idmap-2.9.9-3.el9.x86_64                                                                                                                                113/309 
  Running scriptlet: sssd-common-2.9.9-3.el9.x86_64                                                                                                                                   114/309 
  Upgrading        : sssd-common-2.9.9-3.el9.x86_64                                                                                                                                   114/309 
  Running scriptlet: sssd-common-2.9.9-3.el9.x86_64                                                                                                                                   114/309 
  Installing       : sssd-dbus-2.9.9-3.el9.x86_64                                                                                                                                     115/309 
  Running scriptlet: sssd-dbus-2.9.9-3.el9.x86_64                                                                                                                                     115/309 
  Installing       : sssd-krb5-common-2.9.9-3.el9.x86_64                                                                                                                              116/309 
  Installing       : sssd-krb5-2.9.9-3.el9.x86_64                                                                                                                                     117/309 
  Installing       : sssd-idp-2.9.9-3.el9.x86_64                                                                                                                                      118/309 
  Installing       : python3-sss-2.9.9-3.el9.x86_64                                                                                                                                   119/309 
  Installing       : sssd-tools-2.9.9-3.el9.x86_64                                                                                                                                    120/309 
  Installing       : sssd-common-pac-2.9.9-3.el9.x86_64                                                                                                                               121/309 
  Installing       : sssd-passkey-2.9.9-3.el9.x86_64                                                                                                                                  122/309 
  Running scriptlet: libwbclient-4.24.5-2.el9.x86_64                                                                                                                                  123/309 
  Upgrading        : libwbclient-4.24.5-2.el9.x86_64                                                                                                                                  123/309 
  Upgrading        : samba-client-libs-4.24.5-2.el9.x86_64                                                                                                                            124/309 
  Installing       : words-3.0-39.el9.noarch                                                                                                                                          125/309 
  Installing       : krb5-server-1.21.1-10.el9_9.2.x86_64                                                                                                                             126/309 
  Running scriptlet: krb5-server-1.21.1-10.el9_9.2.x86_64                                                                                                                             126/309 
  Installing       : python3-sss-murmur-2.9.9-3.el9.x86_64                                                                                                                            127/309 
  Installing       : python3-ply-3.11-14.el9.noarch                                                                                                                                   128/309 
  Installing       : python3-pycparser-2.20-6.el9.noarch                                                                                                                              129/309 
  Installing       : python3-cffi-1.14.5-5.el9.x86_64                                                                                                                                 130/309 
  Installing       : python3-cryptography-36.0.1-5.el9_6.x86_64                                                                                                                       131/309 
  Installing       : python3-jwcrypto-1.6.1-1.el9_9.noarch                                                                                                                            132/309 
  Installing       : python3-decorator-4.4.2-6.el9.noarch                                                                                                                             133/309 
  Installing       : python3-gssapi-1.6.9-5.el9.x86_64                                                                                                                                134/309 
  Installing       : python3-ipalib-4.13.4-1.el9_9.1.noarch                                                                                                                           135/309 
  Installing       : python3-ipaclient-4.13.4-1.el9_9.1.noarch                                                                                                                        136/309 
  Installing       : mailcap-2.1.49-5.el9.noarch                                                                                                                                      137/309 
  Installing       : httpd-core-2.4.62-13.el9_8.9.x86_64                                                                                                                              138/309 
  Installing       : mod_auth_gssapi-1.6.3-7.el9.x86_64                                                                                                                               139/309 
  Installing       : mod_lookup_identity-1.0.0-15.el9.x86_64                                                                                                                          140/309 
  Installing       : mod_lua-2.4.62-13.el9_8.9.x86_64                                                                                                                                 141/309 
  Installing       : mod_session-2.4.62-13.el9_8.9.x86_64                                                                                                                             142/309 
  Installing       : mod_ssl-1:2.4.62-13.el9_8.9.x86_64                                                                                                                               143/309 
  Installing       : python3-mod_wsgi-4.7.1-12.el9_6.x86_64                                                                                                                           144/309 
  Installing       : lksctp-tools-1.0.19-3.el9_4.x86_64                                                                                                                               145/309 
  Installing       : libgusb-0.3.8-2.el9.x86_64                                                                                                                                       146/309 
  Installing       : graphite2-1.3.14-9.el9.x86_64                                                                                                                                    147/309 
  Installing       : harfbuzz-2.7.4-10.el9.x86_64                                                                                                                                     148/309 
  Installing       : freetype-2.10.4-10.el9_5.x86_64                                                                                                                                  149/309 
  Installing       : ttmkfdir-3.0.9-65.el9.x86_64                                                                                                                                     150/309 
  Installing       : bluez-libs-5.87+1.git30db66dc971b-1.el9_8.x86_64                                                                                                                 151/309 
  Installing       : bash-completion-1:2.11-5.el9.noarch                                                                                                                              152/309 
  Installing       : adobe-source-code-pro-fonts-2.030.1.050-12.el9.1.noarch                                                                                                          153/309 
  Running scriptlet: xml-common-0.6.3-58.el9.noarch                                                                                                                                   154/309 
  Installing       : xml-common-0.6.3-58.el9.noarch                                                                                                                                   154/309 
  Installing       : fontconfig-2.14.0-2.el9_1.x86_64                                                                                                                                 155/309 
  Running scriptlet: fontconfig-2.14.0-2.el9_1.x86_64                                                                                                                                 155/309 
  Installing       : xkeyboard-config-2.33-2.el9.noarch                                                                                                                               156/309 
  Installing       : libxkbcommon-1.0.3-4.el9.x86_64                                                                                                                                  157/309 
  Installing       : webrtc-audio-processing-0.3.1-8.el9.x86_64                                                                                                                       158/309 
  Installing       : webkit2gtk3-jsc-2.54.3-1.el9_9.x86_64                                                                                                                            159/309 
  Installing       : libproxy-webkitgtk4-0.4.15-35.el9.x86_64                                                                                                                         160/309 
  Installing       : tzdata-java-2026f-1.el9_9.noarch                                                                                                                                 161/309 
  Installing       : sound-theme-freedesktop-0.8-17.el9.noarch                                                                                                                        162/309 
  Running scriptlet: sound-theme-freedesktop-0.8-17.el9.noarch                                                                                                                        162/309 
  Installing       : publicsuffix-list-20210518-3.el9.noarch                                                                                                                          163/309 
  Installing       : httpcomponents-client-4.5.13-7.el9.noarch                                                                                                                        164/309 
  Installing       : open-sans-fonts-1.10-16.el9.noarch                                                                                                                               165/309 
  Installing       : lua-posix-35.0-8.el9.x86_64                                                                                                                                      166/309 
  Installing       : lua-5.4.4-4.el9.x86_64                                                                                                                                           167/309 
  Installing       : copy-jdk-configs-4.0-3.el9.noarch                                                                                                                                168/309 
  Installing       : java-17-openjdk-headless-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                     169/309 
  Running scriptlet: java-17-openjdk-headless-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                     169/309 
  Installing       : jaxb-api-2.3.3-5.el9.noarch                                                                                                                                      170/309 
  Installing       : jboss-logging-3.4.1-9.el9.noarch                                                                                                                                 171/309 
  Installing       : jboss-jaxrs-2.0-api-1.0.0-16.el9.noarch                                                                                                                          172/309 
  Installing       : idm-jss-5.7.0-1.el9.x86_64                                                                                                                                       173/309 
  Installing       : pki-jackson-module-jaxb-annotations-2.21.6-1.el9_9.noarch                                                                                                        174/309 
  Installing       : pki-jackson-jaxrs-json-provider-2.21.6-1.el9_9.noarch                                                                                                            175/309 
  Installing       : pki-resteasy-jackson2-provider-3.0.26-20.el9_9.1.noarch                                                                                                          176/309 
  Installing       : idm-ldapjdk-5.6.0-1.el9.noarch                                                                                                                                   177/309 
  Installing       : ecj-1:4.20-17.el9.noarch                                                                                                                                         178/309 
  Installing       : tomcat-lib-1:9.0.121-3.el9_9.noarch                                                                                                                              179/309 
  Installing       : idm-jss-tomcat-5.7.0-1.el9.x86_64                                                                                                                                180/309 
  Installing       : jdeparser-2.0.3-12.el9.noarch                                                                                                                                    181/309 
  Installing       : jboss-logging-tools-2.2.1-7.el9.noarch                                                                                                                           182/309 
  Installing       : pki-resteasy-core-3.0.26-20.el9_9.1.noarch                                                                                                                       183/309 
  Installing       : pki-resteasy-client-3.0.26-20.el9_9.1.noarch                                                                                                                     184/309 
  Installing       : pki-resteasy-servlet-initializer-3.0.26-20.el9_9.1.noarch                                                                                                        185/309 
  Installing       : libxslt-1.1.34-16.el9.x86_64                                                                                                                                     186/309 
  Installing       : python3-lxml-4.6.5-3.el9_8.1.x86_64                                                                                                                              187/309 
  Installing       : python3-idm-pki-11.7.1-2.el9_9.noarch                                                                                                                            188/309 
  Installing       : idm-pki-base-11.7.1-2.el9_9.noarch                                                                                                                               189/309 
  Running scriptlet: idm-pki-base-11.7.1-2.el9_9.noarch                                                                                                                               189/309 
  Installing       : idm-pki-java-11.7.1-2.el9_9.noarch                                                                                                                               190/309 
  Installing       : idm-pki-tools-11.7.1-2.el9_9.x86_64                                                                                                                              191/309 
  Installing       : libwebp-1.2.0-8.el9_3.x86_64                                                                                                                                     192/309 
  Installing       : libwayland-egl-1.21.0-1.el9.x86_64                                                                                                                               193/309 
  Installing       : libuv-1:1.42.0-2.el9_4.x86_64                                                                                                                                    194/309 
  Installing       : libsbc-1.4-10.el9.x86_64                                                                                                                                         195/309 
  Installing       : libnsl2-2.0.0-1.el9.x86_64                                                                                                                                       196/309 
  Installing       : libmaxminddb-1.5.2-4.el9.x86_64                                                                                                                                  197/309 
  Installing       : libldac-2.0.2.3-10.el9.x86_64                                                                                                                                    198/309 
  Installing       : libfontenc-1.1.3-17.el9.x86_64                                                                                                                                   199/309 
  Installing       : mkfontscale-1.2.1-3.el9.x86_64                                                                                                                                   200/309 
  Installing       : xorg-x11-fonts-Type1-7.5-33.el9.noarch                                                                                                                           201/309 
  Running scriptlet: xorg-x11-fonts-Type1-7.5-33.el9.noarch                                                                                                                           201/309 
  Installing       : libepoxy-1.5.5-4.el9.x86_64                                                                                                                                      202/309 
  Installing       : libdb-utils-5.3.28-57.el9_6.x86_64                                                                                                                               203/309 
  Installing       : python3-lib389-2.9.0-5.el9_9.noarch                                                                                                                              204/309 
  Installing       : 389-ds-base-2.9.0-5.el9_9.x86_64                                                                                                                                 205/309 
  Running scriptlet: 389-ds-base-2.9.0-5.el9_9.x86_64                                                                                                                                 205/309 
  Installing       : slapi-nis-0.60.0-5.el9_3.x86_64                                                                                                                                  206/309 
  Installing       : libasyncns-0.8-22.el9.x86_64                                                                                                                                     207/309 
  Installing       : libXau-1.0.9-8.el9.x86_64                                                                                                                                        208/309 
  Installing       : libxcb-1.13.1-9.el9.x86_64                                                                                                                                       209/309 
  Installing       : libX11-common-1.8.12-1.el9_9.1.noarch                                                                                                                            210/309 
  Installing       : libX11-1.8.12-1.el9_9.1.x86_64                                                                                                                                   211/309 
  Installing       : libXext-1.3.4-8.el9.x86_64                                                                                                                                       212/309 
  Installing       : libXrender-0.9.10-17.el9_9.1.x86_64                                                                                                                              213/309 
  Installing       : cairo-1.17.4-7.el9.x86_64                                                                                                                                        214/309 
  Installing       : libXi-1.7.10-8.el9_9.3.x86_64                                                                                                                                    215/309 
  Installing       : libXfixes-5.0.3-16.el9.x86_64                                                                                                                                    216/309 
  Installing       : libXtst-1.2.3-16.el9_9.1.x86_64                                                                                                                                  217/309 
  Installing       : cairo-gobject-1.17.4-7.el9.x86_64                                                                                                                                218/309 
  Installing       : libXcomposite-0.4.5-7.el9.x86_64                                                                                                                                 219/309 
  Installing       : at-spi2-core-2.40.3-1.el9.x86_64                                                                                                                                 220/309 
  Installing       : at-spi2-atk-2.38.0-4.el9.x86_64                                                                                                                                  221/309 
  Installing       : libXcursor-1.2.0-7.el9.x86_64                                                                                                                                    222/309 
  Installing       : libXdamage-1.1.5-7.el9.x86_64                                                                                                                                    223/309 
  Installing       : libXft-2.3.3-8.el9.x86_64                                                                                                                                        224/309 
  Installing       : pango-1.48.7-4.el9.x86_64                                                                                                                                        225/309 
  Installing       : libXrandr-1.5.2-8.el9.x86_64                                                                                                                                     226/309 
  Installing       : libXinerama-1.1.4-10.el9.x86_64                                                                                                                                  227/309 
  Installing       : lcms2-2.12-3.el9.x86_64                                                                                                                                          228/309 
  Installing       : colord-libs-1.4.5-6.el9_6.x86_64                                                                                                                                 229/309 
  Installing       : jbigkit-libs-2.1-23.el9.x86_64                                                                                                                                   230/309 
  Installing       : libtiff-4.4.0-18.el9_8.1.x86_64                                                                                                                                  231/309 
  Installing       : gdk-pixbuf2-modules-2.42.6-6.el9_8.1.x86_64                                                                                                                      232/309 
  Installing       : ipa-healthcheck-core-0.19-1.el9.noarch                                                                                                                           233/309 
  Installing       : hicolor-icon-theme-0.17-13.el9.noarch                                                                                                                            234/309 
  Installing       : gstreamer1-1.22.12-3.el9_9.1.x86_64                                                                                                                              235/309 
  Installing       : gsm-1.0.19-6.el9.x86_64                                                                                                                                          236/309 
  Installing       : libsndfile-1.0.31-10.el9.x86_64                                                                                                                                  237/309 
  Installing       : pulseaudio-libs-15.0-3.el9.x86_64                                                                                                                                238/309 
  Installing       : libcanberra-0.30-27.el9.x86_64                                                                                                                                   239/309 
  Running scriptlet: libcanberra-0.30-27.el9.x86_64                                                                                                                                   239/309 
  Installing       : fstrm-0.6.1-3.el9.x86_64                                                                                                                                         240/309 
  Installing       : fontawesome-fonts-1:4.7.0-13.el9.noarch                                                                                                                          241/309 
  Installing       : fftw-libs-single-3.3.8-14.el9.x86_64                                                                                                                             242/309 
  Installing       : fdk-aac-free-2.0.0-8.el9.x86_64                                                                                                                                  243/309 
  Installing       : pipewire-1.4.11-1.1.el9_9.x86_64                                                                                                                                 244/309 
  Running scriptlet: pipewire-1.4.11-1.1.el9_9.x86_64                                                                                                                                 244/309 
Created symlink /etc/systemd/user/sockets.target.wants/pipewire.socket → /usr/lib/systemd/user/pipewire.socket.

  Installing       : pipewire-libs-1.4.11-1.1.el9_9.x86_64                                                                                                                            245/309 
  Installing       : wireplumber-0.5.12-1.el9.x86_64                                                                                                                                  246/309 
  Installing       : wireplumber-libs-0.5.12-1.el9.x86_64                                                                                                                             247/309 
  Installing       : pipewire-jack-audio-connection-kit-1.4.11-1.1.el9_9.x86_64                                                                                                       248/309 
  Installing       : pipewire-jack-audio-connection-kit-libs-1.4.11-1.1.el9_9.x86_64                                                                                                  249/309 
  Installing       : dconf-0.40.0-6.el9.x86_64                                                                                                                                        250/309 
  Running scriptlet: dconf-0.40.0-6.el9.x86_64                                                                                                                                        250/309 
  Installing       : bind-license-32:9.16.50-12.el9_9.1.noarch                                                                                                                        251/309 
  Installing       : bind-libs-32:9.16.50-12.el9_9.1.x86_64                                                                                                                           252/309 
  Installing       : bind-utils-32:9.16.50-12.el9_9.1.x86_64                                                                                                                          253/309 
  Installing       : sssd-ipa-2.9.9-3.el9.x86_64                                                                                                                                      254/309 
  Installing       : ipa-client-4.13.4-1.el9_9.1.x86_64                                                                                                                               255/309 
  Running scriptlet: ipa-client-4.13.4-1.el9_9.1.x86_64                                                                                                                               255/309 
  Installing       : almalinux-logos-ipa-90.7-1.el9.noarch                                                                                                                            256/309 
  Installing       : almalinux-logos-httpd-90.7-1.el9.noarch                                                                                                                          257/309 
  Installing       : mod_http2-2.0.26-7.el9_9.1.x86_64                                                                                                                                258/309 
  Installing       : httpd-2.4.62-13.el9_8.9.x86_64                                                                                                                                   259/309 
  Running scriptlet: httpd-2.4.62-13.el9_8.9.x86_64                                                                                                                                   259/309 
  Installing       : ipa-server-common-4.13.4-1.el9_9.1.noarch                                                                                                                        260/309 
  Installing       : python3-ipaserver-4.13.4-1.el9_9.1.noarch                                                                                                                        261/309 
  Installing       : adwaita-cursor-theme-40.1.1-3.el9.noarch                                                                                                                         262/309 
  Installing       : adwaita-icon-theme-40.1.1-3.el9.noarch                                                                                                                           263/309 
  Installing       : abattis-cantarell-fonts-0.301-4.el9.noarch                                                                                                                       264/309 
  Installing       : gsettings-desktop-schemas-40.0-8.el9_7.x86_64                                                                                                                    265/309 
  Installing       : glib-networking-2.68.3-3.el9_9.1.x86_64                                                                                                                          266/309 
  Installing       : libsoup-2.72.0-17.el9_9.6.x86_64                                                                                                                                 267/309 
  Installing       : tracker-3.1.2-3.el9_1.x86_64                                                                                                                                     268/309 
  Running scriptlet: tracker-3.1.2-3.el9_1.x86_64                                                                                                                                     268/309 
  Installing       : libtracker-sparql-3.1.2-3.el9_1.x86_64                                                                                                                           269/309 
  Installing       : libcanberra-gtk3-0.30-27.el9.x86_64                                                                                                                              270/309 
  Installing       : gtk3-3.24.31-11.el9.x86_64                                                                                                                                       271/309 
  Installing       : java-17-openjdk-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                              272/309 
  Running scriptlet: java-17-openjdk-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                              272/309 
  Installing       : java-17-openjdk-devel-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                        273/309 
  Running scriptlet: java-17-openjdk-devel-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                        273/309 
  Running scriptlet: tomcat-1:9.0.121-3.el9_9.noarch                                                                                                                                  274/309 
  Installing       : tomcat-1:9.0.121-3.el9_9.noarch                                                                                                                                  274/309 
  Running scriptlet: tomcat-1:9.0.121-3.el9_9.noarch                                                                                                                                  274/309 
  Running scriptlet: idm-pki-server-11.7.1-2.el9_9.noarch                                                                                                                             275/309 
usermod: no changes

  Installing       : idm-pki-server-11.7.1-2.el9_9.noarch                                                                                                                             275/309 
  Running scriptlet: idm-pki-server-11.7.1-2.el9_9.noarch                                                                                                                             275/309 
  Installing       : idm-pki-acme-11.7.1-2.el9_9.noarch                                                                                                                               276/309 
  Installing       : idm-pki-ca-11.7.1-2.el9_9.noarch                                                                                                                                 277/309 
  Installing       : idm-pki-kra-11.7.1-2.el9_9.noarch                                                                                                                                278/309 
  Running scriptlet: ipa-server-4.13.4-1.el9_9.1.x86_64                                                                                                                               279/309 
  Installing       : ipa-server-4.13.4-1.el9_9.1.x86_64                                                                                                                               279/309 
  Running scriptlet: ipa-server-4.13.4-1.el9_9.1.x86_64                                                                                                                               279/309 
Creating group 'kdcproxy' with GID 991.
Creating user 'kdcproxy' (IPA KDC Proxy User) with UID 991 and GID 991.
Creating group 'ipaapi' with GID 990.
Creating user 'ipaapi' (IPA API User) with UID 990 and GID 990.

  Installing       : pipewire-alsa-1.4.11-1.1.el9_9.x86_64                                                                                                                            280/309 
  Installing       : pipewire-pulseaudio-1.4.11-1.1.el9_9.x86_64                                                                                                                      281/309 
  Running scriptlet: pipewire-pulseaudio-1.4.11-1.1.el9_9.x86_64                                                                                                                      281/309 
Created symlink /etc/systemd/user/sockets.target.wants/pipewire-pulse.socket → /usr/lib/systemd/user/pipewire-pulse.socket.

  Upgrading        : sssd-kcm-2.9.9-3.el9.x86_64                                                                                                                                      282/309 
  Running scriptlet: sssd-kcm-2.9.9-3.el9.x86_64                                                                                                                                      282/309 
  Upgrading        : openssl-devel-1:3.5.9-1.el9_9.x86_64                                                                                                                             283/309 
  Running scriptlet: selinux-policy-38.1.75-2.el9_8.noarch                                                                                                                            284/309 
  Cleanup          : selinux-policy-38.1.75-2.el9_8.noarch                                                                                                                            284/309 
  Running scriptlet: selinux-policy-38.1.75-2.el9_8.noarch                                                                                                                            284/309 
  Cleanup          : openssl-devel-1:3.5.5-6.el9_8.x86_64                                                                                                                             285/309 
  Cleanup          : selinux-policy-targeted-38.1.75-2.el9_8.noarch                                                                                                                   286/309 
  Running scriptlet: selinux-policy-targeted-38.1.75-2.el9_8.noarch                                                                                                                   286/309 
  Cleanup          : python3-policycoreutils-3.6-5.el9.noarch                                                                                                                         287/309 
  Cleanup          : libwbclient-4.23.5-10.el9_8.x86_64                                                                                                                               288/309 
  Cleanup          : samba-client-libs-4.23.5-10.el9_8.x86_64                                                                                                                         289/309 
  Obsoleting       : samba-common-libs-4.23.5-10.el9_8.x86_64                                                                                                                         290/309 
  Running scriptlet: sssd-kcm-2.9.8-4.el9_8.1.x86_64                                                                                                                                  291/309 
  Cleanup          : sssd-kcm-2.9.8-4.el9_8.1.x86_64                                                                                                                                  291/309 
  Running scriptlet: sssd-kcm-2.9.8-4.el9_8.1.x86_64                                                                                                                                  291/309 
  Running scriptlet: sssd-common-2.9.8-4.el9_8.1.x86_64                                                                                                                               292/309 
  Cleanup          : sssd-common-2.9.8-4.el9_8.1.x86_64                                                                                                                               292/309 
  Running scriptlet: sssd-common-2.9.8-4.el9_8.1.x86_64                                                                                                                               292/309 
  Cleanup          : openssl-1:3.5.5-6.el9_8.x86_64                                                                                                                                   293/309 
  Running scriptlet: sssd-client-2.9.8-4.el9_8.1.x86_64                                                                                                                               294/309 
  Cleanup          : sssd-client-2.9.8-4.el9_8.1.x86_64                                                                                                                               294/309 
  Cleanup          : libldb-4.23.5-10.el9_8.x86_64                                                                                                                                    295/309 
  Cleanup          : krb5-libs-1.21.1-10.el9_8.x86_64                                                                                                                                 296/309 
  Cleanup          : openldap-2.6.8-4.el9.x86_64                                                                                                                                      297/309 
  Cleanup          : libsss_certmap-2.9.8-4.el9_8.1.x86_64                                                                                                                            298/309 
  Cleanup          : openssl-fips-provider-1:3.5.5-6.el9_8.x86_64                                                                                                                     299/309 
  Cleanup          : samba-common-4.23.5-10.el9_8.noarch                                                                                                                              300/309 
  Cleanup          : openssl-libs-1:3.5.5-6.el9_8.x86_64                                                                                                                              301/309 
  Cleanup          : libtalloc-2.4.3-1.el9.x86_64                                                                                                                                     302/309 
  Cleanup          : libtdb-1.4.14-1.el9.x86_64                                                                                                                                       303/309 
  Cleanup          : libsss_idmap-2.9.8-4.el9_8.1.x86_64                                                                                                                              304/309 
  Cleanup          : libsss_nss_idmap-2.9.8-4.el9_8.1.x86_64                                                                                                                          305/309 
  Cleanup          : libsss_sudo-2.9.8-4.el9_8.1.x86_64                                                                                                                               306/309 
  Cleanup          : sssd-nfs-idmap-2.9.8-4.el9_8.1.x86_64                                                                                                                            307/309 
  Cleanup          : dbus-libs-1:1.12.20-8.el9.x86_64                                                                                                                                 308/309 
  Running scriptlet: policycoreutils-3.6-5.el9.x86_64                                                                                                                                 309/309 
  Cleanup          : policycoreutils-3.6-5.el9.x86_64                                                                                                                                 309/309 
  Running scriptlet: selinux-policy-targeted-38.1.86-1.el9.noarch                                                                                                                     309/309 
  Running scriptlet: ipa-selinux-4.13.4-1.el9_9.1.noarch                                                                                                                              309/309 
  Running scriptlet: nss-3.124.0-5.el9_6.x86_64                                                                                                                                       309/309 
  Running scriptlet: sssd-common-2.9.9-3.el9.x86_64                                                                                                                                   309/309 
  Running scriptlet: fontconfig-2.14.0-2.el9_1.x86_64                                                                                                                                 309/309 
  Running scriptlet: copy-jdk-configs-4.0-3.el9.noarch                                                                                                                                309/309 
  Running scriptlet: java-17-openjdk-headless-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                     309/309 
  Running scriptlet: wireplumber-0.5.12-1.el9.x86_64                                                                                                                                  309/309 
Created symlink /etc/systemd/user/pipewire-session-manager.service → /usr/lib/systemd/user/wireplumber.service.
Created symlink /etc/systemd/user/pipewire.service.wants/wireplumber.service → /usr/lib/systemd/user/wireplumber.service.

  Running scriptlet: dconf-0.40.0-6.el9.x86_64                                                                                                                                        309/309 
  Running scriptlet: httpd-2.4.62-13.el9_8.9.x86_64                                                                                                                                   309/309 
  Running scriptlet: java-17-openjdk-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                              309/309 
  Running scriptlet: java-17-openjdk-devel-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                        309/309 
  Running scriptlet: ipa-server-4.13.4-1.el9_9.1.x86_64                                                                                                                               309/309 
  Running scriptlet: policycoreutils-3.6-5.el9.x86_64                                                                                                                                 309/309 
Creating group 'pipewire' with GID 989.
Creating user 'pipewire' (PipeWire System Daemon) with UID 989 and GID 989.

  Verifying        : 389-ds-base-2.9.0-5.el9_9.x86_64                                                                                                                                   1/309 
  Verifying        : 389-ds-base-libs-2.9.0-5.el9_9.x86_64                                                                                                                              2/309 
  Verifying        : abattis-cantarell-fonts-0.301-4.el9.noarch                                                                                                                         3/309 
  Verifying        : adwaita-cursor-theme-40.1.1-3.el9.noarch                                                                                                                           4/309 
  Verifying        : adwaita-icon-theme-40.1.1-3.el9.noarch                                                                                                                             5/309 
  Verifying        : almalinux-logos-httpd-90.7-1.el9.noarch                                                                                                                            6/309 
  Verifying        : almalinux-logos-ipa-90.7-1.el9.noarch                                                                                                                              7/309 
  Verifying        : alsa-lib-1.2.16.1-1.el9.x86_64                                                                                                                                     8/309 
  Verifying        : apache-commons-cli-1.4-20.el9.noarch                                                                                                                               9/309 
  Verifying        : apache-commons-codec-1.15-10.el9.noarch                                                                                                                           10/309 
  Verifying        : apache-commons-io-1:2.8.0-12.el9.noarch                                                                                                                           11/309 
  Verifying        : apache-commons-lang3-3.12.0-10.el9.noarch                                                                                                                         12/309 
  Verifying        : apache-commons-logging-1.2-33.el9.noarch                                                                                                                          13/309 
  Verifying        : apache-commons-net-3.6-17.el9.noarch                                                                                                                              14/309 
  Verifying        : apr-1.7.0-12.el9_3.x86_64                                                                                                                                         15/309 
  Verifying        : apr-util-1.6.1-23.el9_8.1.x86_64                                                                                                                                  16/309 
  Verifying        : apr-util-bdb-1.6.1-23.el9_8.1.x86_64                                                                                                                              17/309 
  Verifying        : apr-util-openssl-1.6.1-23.el9_8.1.x86_64                                                                                                                          18/309 
  Verifying        : at-spi2-atk-2.38.0-4.el9.x86_64                                                                                                                                   19/309 
  Verifying        : at-spi2-core-2.40.3-1.el9.x86_64                                                                                                                                  20/309 
  Verifying        : atk-2.36.0-5.el9.x86_64                                                                                                                                           21/309 
  Verifying        : augeas-libs-1.14.1-3.el9.x86_64                                                                                                                                   22/309 
  Verifying        : bind-libs-32:9.16.50-12.el9_9.1.x86_64                                                                                                                            23/309 
  Verifying        : bind-license-32:9.16.50-12.el9_9.1.noarch                                                                                                                         24/309 
  Verifying        : bind-utils-32:9.16.50-12.el9_9.1.x86_64                                                                                                                           25/309 
  Verifying        : cairo-1.17.4-7.el9.x86_64                                                                                                                                         26/309 
  Verifying        : cairo-gobject-1.17.4-7.el9.x86_64                                                                                                                                 27/309 
  Verifying        : certmonger-0.79.21-1.el9.x86_64                                                                                                                                   28/309 
  Verifying        : colord-libs-1.4.5-6.el9_6.x86_64                                                                                                                                  29/309 
  Verifying        : copy-jdk-configs-4.0-3.el9.noarch                                                                                                                                 30/309 
  Verifying        : cyrus-sasl-md5-2.1.27-22.el9.x86_64                                                                                                                               31/309 
  Verifying        : dconf-0.40.0-6.el9.x86_64                                                                                                                                         32/309 
  Verifying        : ecj-1:4.20-17.el9.noarch                                                                                                                                          33/309 
  Verifying        : fdk-aac-free-2.0.0-8.el9.x86_64                                                                                                                                   34/309 
  Verifying        : fftw-libs-single-3.3.8-14.el9.x86_64                                                                                                                              35/309 
  Verifying        : flac-libs-1.3.3-10.el9_2.1.x86_64                                                                                                                                 36/309 
  Verifying        : fontawesome-fonts-1:4.7.0-13.el9.noarch                                                                                                                           37/309 
  Verifying        : fontconfig-2.14.0-2.el9_1.x86_64                                                                                                                                  38/309 
  Verifying        : fribidi-1.0.10-6.el9.2.x86_64                                                                                                                                     39/309 
  Verifying        : fstrm-0.6.1-3.el9.x86_64                                                                                                                                          40/309 
  Verifying        : gdk-pixbuf2-2.42.6-6.el9_8.1.x86_64                                                                                                                               41/309 
  Verifying        : gdk-pixbuf2-modules-2.42.6-6.el9_8.1.x86_64                                                                                                                       42/309 
  Verifying        : gsm-1.0.19-6.el9.x86_64                                                                                                                                           43/309 
  Verifying        : gstreamer1-1.22.12-3.el9_9.1.x86_64                                                                                                                               44/309 
  Verifying        : gtk-update-icon-cache-3.24.31-11.el9.x86_64                                                                                                                       45/309 
  Verifying        : gtk3-3.24.31-11.el9.x86_64                                                                                                                                        46/309 
  Verifying        : hicolor-icon-theme-0.17-13.el9.noarch                                                                                                                             47/309 
  Verifying        : httpcomponents-client-4.5.13-7.el9.noarch                                                                                                                         48/309 
  Verifying        : httpcomponents-core-4.4.13-11.el9.noarch                                                                                                                          49/309 
  Verifying        : httpd-2.4.62-13.el9_8.9.x86_64                                                                                                                                    50/309 
  Verifying        : httpd-core-2.4.62-13.el9_8.9.x86_64                                                                                                                               51/309 
  Verifying        : httpd-filesystem-2.4.62-13.el9_8.9.noarch                                                                                                                         52/309 
  Verifying        : httpd-tools-2.4.62-13.el9_8.9.x86_64                                                                                                                              53/309 
  Verifying        : idm-jss-5.7.0-1.el9.x86_64                                                                                                                                        54/309 
  Verifying        : idm-jss-tomcat-5.7.0-1.el9.x86_64                                                                                                                                 55/309 
  Verifying        : idm-ldapjdk-5.6.0-1.el9.noarch                                                                                                                                    56/309 
  Verifying        : idm-pki-acme-11.7.1-2.el9_9.noarch                                                                                                                                57/309 
  Verifying        : idm-pki-base-11.7.1-2.el9_9.noarch                                                                                                                                58/309 
  Verifying        : idm-pki-ca-11.7.1-2.el9_9.noarch                                                                                                                                  59/309 
  Verifying        : idm-pki-java-11.7.1-2.el9_9.noarch                                                                                                                                60/309 
  Verifying        : idm-pki-kra-11.7.1-2.el9_9.noarch                                                                                                                                 61/309 
  Verifying        : idm-pki-server-11.7.1-2.el9_9.noarch                                                                                                                              62/309 
  Verifying        : idm-pki-tools-11.7.1-2.el9_9.x86_64                                                                                                                               63/309 
  Verifying        : ipa-client-4.13.4-1.el9_9.1.x86_64                                                                                                                                64/309 
  Verifying        : ipa-client-common-4.13.4-1.el9_9.1.noarch                                                                                                                         65/309 
  Verifying        : ipa-common-4.13.4-1.el9_9.1.noarch                                                                                                                                66/309 
  Verifying        : ipa-healthcheck-core-0.19-1.el9.noarch                                                                                                                            67/309 
  Verifying        : ipa-selinux-4.13.4-1.el9_9.1.noarch                                                                                                                               68/309 
  Verifying        : ipa-server-4.13.4-1.el9_9.1.x86_64                                                                                                                                69/309 
  Verifying        : ipa-server-common-4.13.4-1.el9_9.1.noarch                                                                                                                         70/309 
  Verifying        : jakarta-activation-1.2.2-8.el9.noarch                                                                                                                             71/309 
  Verifying        : jakarta-annotations-1.3.5-16.el9.noarch                                                                                                                           72/309 
  Verifying        : java-17-openjdk-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                               73/309 
  Verifying        : java-17-openjdk-devel-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                         74/309 
  Verifying        : java-17-openjdk-headless-1:17.0.21.1.2-2.2.el9.alma.1.x86_64                                                                                                      75/309 
  Verifying        : javapackages-filesystem-6.4.0-1.el9.noarch                                                                                                                        76/309 
  Verifying        : javapackages-tools-6.4.0-1.el9.noarch                                                                                                                             77/309 
  Verifying        : jaxb-api-2.3.3-5.el9.noarch                                                                                                                                       78/309 
  Verifying        : jbigkit-libs-2.1-23.el9.x86_64                                                                                                                                    79/309 
  Verifying        : jboss-jaxrs-2.0-api-1.0.0-16.el9.noarch                                                                                                                           80/309 
  Verifying        : jboss-logging-3.4.1-9.el9.noarch                                                                                                                                  81/309 
  Verifying        : jboss-logging-tools-2.2.1-7.el9.noarch                                                                                                                            82/309 
  Verifying        : jdeparser-2.0.3-12.el9.noarch                                                                                                                                     83/309 
  Verifying        : lcms2-2.12-3.el9.x86_64                                                                                                                                           84/309 
  Verifying        : libX11-1.8.12-1.el9_9.1.x86_64                                                                                                                                    85/309 
  Verifying        : libX11-common-1.8.12-1.el9_9.1.noarch                                                                                                                             86/309 
  Verifying        : libXau-1.0.9-8.el9.x86_64                                                                                                                                         87/309 
  Verifying        : libXcomposite-0.4.5-7.el9.x86_64                                                                                                                                  88/309 
  Verifying        : libXcursor-1.2.0-7.el9.x86_64                                                                                                                                     89/309 
  Verifying        : libXdamage-1.1.5-7.el9.x86_64                                                                                                                                     90/309 
  Verifying        : libXext-1.3.4-8.el9.x86_64                                                                                                                                        91/309 
  Verifying        : libXfixes-5.0.3-16.el9.x86_64                                                                                                                                     92/309 
  Verifying        : libXft-2.3.3-8.el9.x86_64                                                                                                                                         93/309 
  Verifying        : libXi-1.7.10-8.el9_9.3.x86_64                                                                                                                                     94/309 
  Verifying        : libXinerama-1.1.4-10.el9.x86_64                                                                                                                                   95/309 
  Verifying        : libXrandr-1.5.2-8.el9.x86_64                                                                                                                                      96/309 
  Verifying        : libXrender-0.9.10-17.el9_9.1.x86_64                                                                                                                               97/309 
  Verifying        : libXtst-1.2.3-16.el9_9.1.x86_64                                                                                                                                   98/309 
  Verifying        : libasyncns-0.8-22.el9.x86_64                                                                                                                                      99/309 
  Verifying        : libcanberra-0.30-27.el9.x86_64                                                                                                                                   100/309 
  Verifying        : libcanberra-gtk3-0.30-27.el9.x86_64                                                                                                                              101/309 
  Verifying        : libdb-utils-5.3.28-57.el9_6.x86_64                                                                                                                               102/309 
  Verifying        : libepoxy-1.5.5-4.el9.x86_64                                                                                                                                      103/309 
  Verifying        : libfontenc-1.1.3-17.el9.x86_64                                                                                                                                   104/309 
  Verifying        : libjose-14-1.el9.x86_64                                                                                                                                          105/309 
  Verifying        : libjpeg-turbo-2.0.90-7.el9.x86_64                                                                                                                                106/309 
  Verifying        : libldac-2.0.2.3-10.el9.x86_64                                                                                                                                    107/309 
  Verifying        : libmaxminddb-1.5.2-4.el9.x86_64                                                                                                                                  108/309 
  Verifying        : libnsl2-2.0.0-1.el9.x86_64                                                                                                                                       109/309 
  Verifying        : libogg-2:1.3.4-6.el9.x86_64                                                                                                                                      110/309 
  Verifying        : libproxy-webkitgtk4-0.4.15-35.el9.x86_64                                                                                                                         111/309 
  Verifying        : libsbc-1.4-10.el9.x86_64                                                                                                                                         112/309 
  Verifying        : libsndfile-1.0.31-10.el9.x86_64                                                                                                                                  113/309 
  Verifying        : libsoup-2.72.0-17.el9_9.6.x86_64                                                                                                                                 114/309 
  Verifying        : libstemmer-0-18.585svn.el9.x86_64                                                                                                                                115/309 
  Verifying        : libtiff-4.4.0-18.el9_8.1.x86_64                                                                                                                                  116/309 
  Verifying        : libtracker-sparql-3.1.2-3.el9_1.x86_64                                                                                                                           117/309 
  Verifying        : libuv-1:1.42.0-2.el9_4.x86_64                                                                                                                                    118/309 
  Verifying        : libvorbis-1:1.3.7-5.el9.x86_64                                                                                                                                   119/309 
  Verifying        : libwayland-client-1.21.0-1.el9.x86_64                                                                                                                            120/309 
  Verifying        : libwayland-cursor-1.21.0-1.el9.x86_64                                                                                                                            121/309 
  Verifying        : libwayland-egl-1.21.0-1.el9.x86_64                                                                                                                               122/309 
  Verifying        : libwebp-1.2.0-8.el9_3.x86_64                                                                                                                                     123/309 
  Verifying        : libxcb-1.13.1-9.el9.x86_64                                                                                                                                       124/309 
  Verifying        : libxkbcommon-1.0.3-4.el9.x86_64                                                                                                                                  125/309 
  Verifying        : libxslt-1.1.34-16.el9.x86_64                                                                                                                                     126/309 
  Verifying        : lua-5.4.4-4.el9.x86_64                                                                                                                                           127/309 
  Verifying        : lua-posix-35.0-8.el9.x86_64                                                                                                                                      128/309 
  Verifying        : mkfontscale-1.2.1-3.el9.x86_64                                                                                                                                   129/309 
  Verifying        : mod_auth_gssapi-1.6.3-7.el9.x86_64                                                                                                                               130/309 
  Verifying        : mod_http2-2.0.26-7.el9_9.1.x86_64                                                                                                                                131/309 
  Verifying        : mod_lookup_identity-1.0.0-15.el9.x86_64                                                                                                                          132/309 
  Verifying        : mod_lua-2.4.62-13.el9_8.9.x86_64                                                                                                                                 133/309 
  Verifying        : mod_session-2.4.62-13.el9_8.9.x86_64                                                                                                                             134/309 
  Verifying        : mod_ssl-1:2.4.62-13.el9_8.9.x86_64                                                                                                                               135/309 
  Verifying        : nspr-4.39.0-5.el9_6.x86_64                                                                                                                                       136/309 
  Verifying        : nss-3.124.0-5.el9_6.x86_64                                                                                                                                       137/309 
  Verifying        : nss-softokn-3.124.0-5.el9_6.x86_64                                                                                                                               138/309 
  Verifying        : nss-softokn-freebl-3.124.0-5.el9_6.x86_64                                                                                                                        139/309 
  Verifying        : nss-sysinit-3.124.0-5.el9_6.x86_64                                                                                                                               140/309 
  Verifying        : nss-tools-3.124.0-5.el9_6.x86_64                                                                                                                                 141/309 
  Verifying        : nss-util-3.124.0-5.el9_6.x86_64                                                                                                                                  142/309 
  Verifying        : oddjob-0.34.7-7.el9.x86_64                                                                                                                                       143/309 
  Verifying        : oddjob-mkhomedir-0.34.7-7.el9.x86_64                                                                                                                             144/309 
  Verifying        : open-sans-fonts-1.10-16.el9.noarch                                                                                                                               145/309 
  Verifying        : openssl-perl-1:3.5.9-1.el9_9.x86_64                                                                                                                              146/309 
  Verifying        : opus-1.3.1-10.el9.x86_64                                                                                                                                         147/309 
  Verifying        : pango-1.48.7-4.el9.x86_64                                                                                                                                        148/309 
  Verifying        : pipewire-1.4.11-1.1.el9_9.x86_64                                                                                                                                 149/309 
  Verifying        : pipewire-alsa-1.4.11-1.1.el9_9.x86_64                                                                                                                            150/309 
  Verifying        : pipewire-jack-audio-connection-kit-1.4.11-1.1.el9_9.x86_64                                                                                                       151/309 
  Verifying        : pipewire-jack-audio-connection-kit-libs-1.4.11-1.1.el9_9.x86_64                                                                                                  152/309 
  Verifying        : pipewire-libs-1.4.11-1.1.el9_9.x86_64                                                                                                                            153/309 
  Verifying        : pipewire-pulseaudio-1.4.11-1.1.el9_9.x86_64                                                                                                                      154/309 
  Verifying        : pixman-0.40.0-6.el9_3.x86_64                                                                                                                                     155/309 
  Verifying        : pki-jackson-annotations-2.21-1.el9_8.noarch                                                                                                                      156/309 
  Verifying        : pki-jackson-core-2.21.6-1.el9_9.1.noarch                                                                                                                         157/309 
  Verifying        : pki-jackson-databind-2.21.6-1.el9_9.1.noarch                                                                                                                     158/309 
  Verifying        : pki-jackson-jaxrs-json-provider-2.21.6-1.el9_9.noarch                                                                                                            159/309 
  Verifying        : pki-jackson-jaxrs-providers-2.21.6-1.el9_9.noarch                                                                                                                160/309 
  Verifying        : pki-jackson-module-jaxb-annotations-2.21.6-1.el9_9.noarch                                                                                                        161/309 
  Verifying        : pki-resteasy-client-3.0.26-20.el9_9.1.noarch                                                                                                                     162/309 
  Verifying        : pki-resteasy-core-3.0.26-20.el9_9.1.noarch                                                                                                                       163/309 
  Verifying        : pki-resteasy-jackson2-provider-3.0.26-20.el9_9.1.noarch                                                                                                          164/309 
  Verifying        : pki-resteasy-servlet-initializer-3.0.26-20.el9_9.1.noarch                                                                                                        165/309 
  Verifying        : policycoreutils-python-utils-3.6-9.el9.noarch                                                                                                                    166/309 
  Verifying        : publicsuffix-list-20210518-3.el9.noarch                                                                                                                          167/309 
  Verifying        : pulseaudio-libs-15.0-3.el9.x86_64                                                                                                                                168/309 
  Verifying        : python3-argcomplete-1.12.0-5.el9.noarch                                                                                                                          169/309 
  Verifying        : python3-augeas-0.5.0-25.el9.noarch                                                                                                                               170/309 
  Verifying        : python3-gssapi-1.6.9-5.el9.x86_64                                                                                                                                171/309 
  Verifying        : python3-idm-pki-11.7.1-2.el9_9.noarch                                                                                                                            172/309 
  Verifying        : python3-ipaclient-4.13.4-1.el9_9.1.noarch                                                                                                                        173/309 
  Verifying        : python3-ipalib-4.13.4-1.el9_9.1.noarch                                                                                                                           174/309 
  Verifying        : python3-ipaserver-4.13.4-1.el9_9.1.noarch                                                                                                                        175/309 
  Verifying        : python3-jwcrypto-1.6.1-1.el9_9.noarch                                                                                                                            176/309 
  Verifying        : python3-kdcproxy-1.1.0-1.el9.noarch                                                                                                                              177/309 
  Verifying        : python3-ldap-3.4.7-1.el9.x86_64                                                                                                                                  178/309 
  Verifying        : python3-lib389-2.9.0-5.el9_9.noarch                                                                                                                              179/309 
  Verifying        : python3-lxml-4.6.5-3.el9_8.1.x86_64                                                                                                                              180/309 
  Verifying        : python3-mod_wsgi-4.7.1-12.el9_6.x86_64                                                                                                                           181/309 
  Verifying        : python3-netaddr-0.10.1-3.el9.noarch                                                                                                                              182/309 
  Verifying        : python3-psutil-5.8.0-12.el9.x86_64                                                                                                                               183/309 
  Verifying        : python3-pyasn1-0.6.4-1.el9.noarch                                                                                                                                184/309 
  Verifying        : python3-pyasn1-modules-0.6.4-1.el9.noarch                                                                                                                        185/309 
  Verifying        : python3-pyusb-1.0.2-13.el9.noarch                                                                                                                                186/309 
  Verifying        : python3-qrcode-8.0-2.el9.noarch                                                                                                                                  187/309 
  Verifying        : python3-yubico-1.3.3-7.el9.noarch                                                                                                                                188/309 
  Verifying        : rtkit-0.11-29.el9.x86_64                                                                                                                                         189/309 
  Verifying        : slapi-nis-0.60.0-5.el9_3.x86_64                                                                                                                                  190/309 
  Verifying        : slf4j-1.7.30-16.el9.noarch                                                                                                                                       191/309 
  Verifying        : slf4j-jdk14-1.7.30-16.el9.noarch                                                                                                                                 192/309 
  Verifying        : softhsm-2.6.1-11.el9.x86_64                                                                                                                                      193/309 
  Verifying        : sound-theme-freedesktop-0.8-17.el9.noarch                                                                                                                        194/309 
  Verifying        : sscg-4.0.3-2.el9.x86_64                                                                                                                                          195/309 
  Verifying        : sssd-idp-2.9.9-3.el9.x86_64                                                                                                                                      196/309 
  Verifying        : tomcat-1:9.0.121-3.el9_9.noarch                                                                                                                                  197/309 
  Verifying        : tomcat-el-3.0-api-1:9.0.121-3.el9_9.noarch                                                                                                                       198/309 
  Verifying        : tomcat-jsp-2.3-api-1:9.0.121-3.el9_9.noarch                                                                                                                      199/309 
  Verifying        : tomcat-lib-1:9.0.121-3.el9_9.noarch                                                                                                                              200/309 
  Verifying        : tomcat-servlet-4.0-api-1:9.0.121-3.el9_9.noarch                                                                                                                  201/309 
  Verifying        : tracker-3.1.2-3.el9_1.x86_64                                                                                                                                     202/309 
  Verifying        : ttmkfdir-3.0.9-65.el9.x86_64                                                                                                                                     203/309 
  Verifying        : tzdata-java-2026f-1.el9_9.noarch                                                                                                                                 204/309 
  Verifying        : webkit2gtk3-jsc-2.54.3-1.el9_9.x86_64                                                                                                                            205/309 
  Verifying        : webrtc-audio-processing-0.3.1-8.el9.x86_64                                                                                                                       206/309 
  Verifying        : wireplumber-0.5.12-1.el9.x86_64                                                                                                                                  207/309 
  Verifying        : wireplumber-libs-0.5.12-1.el9.x86_64                                                                                                                             208/309 
  Verifying        : xkeyboard-config-2.33-2.el9.noarch                                                                                                                               209/309 
  Verifying        : xml-common-0.6.3-58.el9.noarch                                                                                                                                   210/309 
  Verifying        : xml-commons-apis-1.4.01-39.el9.noarch                                                                                                                            211/309 
  Verifying        : xml-commons-resolver-1.2-42.el9.noarch                                                                                                                           212/309 
  Verifying        : xorg-x11-fonts-Type1-7.5-33.el9.noarch                                                                                                                           213/309 
  Verifying        : adobe-source-code-pro-fonts-2.030.1.050-12.el9.1.noarch                                                                                                          214/309 
  Verifying        : autofs-1:5.1.7-68.el9.x86_64                                                                                                                                     215/309 
  Verifying        : bash-completion-1:2.11-5.el9.noarch                                                                                                                              216/309 
  Verifying        : bluez-libs-5.87+1.git30db66dc971b-1.el9_8.x86_64                                                                                                                 217/309 
  Verifying        : cups-libs-1:2.3.3op2-39.el9_8.x86_64                                                                                                                             218/309 
  Verifying        : cyrus-sasl-gssapi-2.1.27-22.el9.x86_64                                                                                                                           219/309 
  Verifying        : cyrus-sasl-plain-2.1.27-22.el9.x86_64                                                                                                                            220/309 
  Verifying        : dbus-tools-1:1.12.20-10.el9.x86_64                                                                                                                               221/309 
  Verifying        : freetype-2.10.4-10.el9_5.x86_64                                                                                                                                  222/309 
  Verifying        : glib-networking-2.68.3-3.el9_9.1.x86_64                                                                                                                          223/309 
  Verifying        : graphite2-1.3.14-9.el9.x86_64                                                                                                                                    224/309 
  Verifying        : gsettings-desktop-schemas-40.0-8.el9_7.x86_64                                                                                                                    225/309 
  Verifying        : harfbuzz-2.7.4-10.el9.x86_64                                                                                                                                     226/309 
  Verifying        : krb5-pkinit-1.21.1-10.el9_9.2.x86_64                                                                                                                             227/309 
  Verifying        : krb5-server-1.21.1-10.el9_9.2.x86_64                                                                                                                             228/309 
  Verifying        : krb5-workstation-1.21.1-10.el9_9.2.x86_64                                                                                                                        229/309 
  Verifying        : libgusb-0.3.8-2.el9.x86_64                                                                                                                                       230/309 
  Verifying        : libipa_hbac-2.9.9-3.el9.x86_64                                                                                                                                   231/309 
  Verifying        : libkadm5-1.21.1-10.el9_9.2.x86_64                                                                                                                                232/309 
  Verifying        : libpng-2:1.6.37-17.el9.x86_64                                                                                                                                    233/309 
  Verifying        : libproxy-0.4.15-35.el9.x86_64                                                                                                                                    234/309 
  Verifying        : libsss_autofs-2.9.9-3.el9.x86_64                                                                                                                                 235/309 
  Verifying        : lksctp-tools-1.0.19-3.el9_4.x86_64                                                                                                                               236/309 
  Verifying        : mailcap-2.1.49-5.el9.noarch                                                                                                                                      237/309 
  Verifying        : openldap-clients-2.6.13-1.el9.x86_64                                                                                                                             238/309 
  Verifying        : python3-cffi-1.14.5-5.el9.x86_64                                                                                                                                 239/309 
  Verifying        : python3-cryptography-36.0.1-5.el9_6.x86_64                                                                                                                       240/309 
  Verifying        : python3-decorator-4.4.2-6.el9.noarch                                                                                                                             241/309 
  Verifying        : python3-dns-2.6.1-3.el9.noarch                                                                                                                                   242/309 
  Verifying        : python3-libipa_hbac-2.9.9-3.el9.x86_64                                                                                                                           243/309 
  Verifying        : python3-ply-3.11-14.el9.noarch                                                                                                                                   244/309 
  Verifying        : python3-pycparser-2.20-6.el9.noarch                                                                                                                              245/309 
  Verifying        : python3-sss-2.9.9-3.el9.x86_64                                                                                                                                   246/309 
  Verifying        : python3-sss-murmur-2.9.9-3.el9.x86_64                                                                                                                            247/309 
  Verifying        : python3-sssdconfig-2.9.9-3.el9.noarch                                                                                                                            248/309 
  Verifying        : samba-core-libs-4.24.5-2.el9.x86_64                                                                                                                              249/309 
  Verifying        : samba-ndr-libs-4.24.5-2.el9.x86_64                                                                                                                               250/309 
  Verifying        : samba-common-libs-4.23.5-10.el9_8.x86_64                                                                                                                         251/309 
  Verifying        : sssd-common-pac-2.9.9-3.el9.x86_64                                                                                                                               252/309 
  Verifying        : sssd-dbus-2.9.9-3.el9.x86_64                                                                                                                                     253/309 
  Verifying        : sssd-ipa-2.9.9-3.el9.x86_64                                                                                                                                      254/309 
  Verifying        : sssd-krb5-2.9.9-3.el9.x86_64                                                                                                                                     255/309 
  Verifying        : sssd-krb5-common-2.9.9-3.el9.x86_64                                                                                                                              256/309 
  Verifying        : sssd-passkey-2.9.9-3.el9.x86_64                                                                                                                                  257/309 
  Verifying        : sssd-tools-2.9.9-3.el9.x86_64                                                                                                                                    258/309 
  Verifying        : words-3.0-39.el9.noarch                                                                                                                                          259/309 
  Verifying        : openssl-devel-1:3.5.9-1.el9_9.x86_64                                                                                                                             260/309 
  Verifying        : openssl-devel-1:3.5.5-6.el9_8.x86_64                                                                                                                             261/309 
  Verifying        : python3-policycoreutils-3.6-9.el9.noarch                                                                                                                         262/309 
  Verifying        : python3-policycoreutils-3.6-5.el9.noarch                                                                                                                         263/309 
  Verifying        : dbus-libs-1:1.12.20-10.el9.x86_64                                                                                                                                264/309 
  Verifying        : dbus-libs-1:1.12.20-8.el9.x86_64                                                                                                                                 265/309 
  Verifying        : krb5-libs-1.21.1-10.el9_9.2.x86_64                                                                                                                               266/309 
  Verifying        : krb5-libs-1.21.1-10.el9_8.x86_64                                                                                                                                 267/309 
  Verifying        : libldb-4.24.5-2.el9.x86_64                                                                                                                                       268/309 
  Verifying        : libldb-4.23.5-10.el9_8.x86_64                                                                                                                                    269/309 
  Verifying        : libsss_certmap-2.9.9-3.el9.x86_64                                                                                                                                270/309 
  Verifying        : libsss_certmap-2.9.8-4.el9_8.1.x86_64                                                                                                                            271/309 
  Verifying        : libsss_idmap-2.9.9-3.el9.x86_64                                                                                                                                  272/309 
  Verifying        : libsss_idmap-2.9.8-4.el9_8.1.x86_64                                                                                                                              273/309 
  Verifying        : libsss_nss_idmap-2.9.9-3.el9.x86_64                                                                                                                              274/309 
  Verifying        : libsss_nss_idmap-2.9.8-4.el9_8.1.x86_64                                                                                                                          275/309 
  Verifying        : libsss_sudo-2.9.9-3.el9.x86_64                                                                                                                                   276/309 
  Verifying        : libsss_sudo-2.9.8-4.el9_8.1.x86_64                                                                                                                               277/309 
  Verifying        : libtalloc-2.4.4-1.el9.x86_64                                                                                                                                     278/309 
  Verifying        : libtalloc-2.4.3-1.el9.x86_64                                                                                                                                     279/309 
  Verifying        : libtdb-1.4.15-1.el9.x86_64                                                                                                                                       280/309 
  Verifying        : libtdb-1.4.14-1.el9.x86_64                                                                                                                                       281/309 
  Verifying        : libwbclient-4.24.5-2.el9.x86_64                                                                                                                                  282/309 
  Verifying        : libwbclient-4.23.5-10.el9_8.x86_64                                                                                                                               283/309 
  Verifying        : openldap-2.6.13-1.el9.x86_64                                                                                                                                     284/309 
  Verifying        : openldap-2.6.8-4.el9.x86_64                                                                                                                                      285/309 
  Verifying        : openssl-1:3.5.9-1.el9_9.x86_64                                                                                                                                   286/309 
  Verifying        : openssl-1:3.5.5-6.el9_8.x86_64                                                                                                                                   287/309 
  Verifying        : openssl-fips-provider-1:3.5.9-1.el9_9.x86_64                                                                                                                     288/309 
  Verifying        : openssl-fips-provider-1:3.5.5-6.el9_8.x86_64                                                                                                                     289/309 
  Verifying        : openssl-libs-1:3.5.9-1.el9_9.x86_64                                                                                                                              290/309 
  Verifying        : openssl-libs-1:3.5.5-6.el9_8.x86_64                                                                                                                              291/309 
  Verifying        : policycoreutils-3.6-9.el9.x86_64                                                                                                                                 292/309 
  Verifying        : policycoreutils-3.6-5.el9.x86_64                                                                                                                                 293/309 
  Verifying        : samba-client-libs-4.24.5-2.el9.x86_64                                                                                                                            294/309 
  Verifying        : samba-client-libs-4.23.5-10.el9_8.x86_64                                                                                                                         295/309 
  Verifying        : samba-common-4.24.5-2.el9.noarch                                                                                                                                 296/309 
  Verifying        : samba-common-4.23.5-10.el9_8.noarch                                                                                                                              297/309 
  Verifying        : selinux-policy-38.1.86-1.el9.noarch                                                                                                                              298/309 
  Verifying        : selinux-policy-38.1.75-2.el9_8.noarch                                                                                                                            299/309 
  Verifying        : selinux-policy-targeted-38.1.86-1.el9.noarch                                                                                                                     300/309 
  Verifying        : selinux-policy-targeted-38.1.75-2.el9_8.noarch                                                                                                                   301/309 
  Verifying        : sssd-client-2.9.9-3.el9.x86_64                                                                                                                                   302/309 
  Verifying        : sssd-client-2.9.8-4.el9_8.1.x86_64                                                                                                                               303/309 
  Verifying        : sssd-common-2.9.9-3.el9.x86_64                                                                                                                                   304/309 
  Verifying        : sssd-common-2.9.8-4.el9_8.1.x86_64                                                                                                                               305/309 
  Verifying        : sssd-kcm-2.9.9-3.el9.x86_64                                                                                                                                      306/309 
  Verifying        : sssd-kcm-2.9.8-4.el9_8.1.x86_64                                                                                                                                  307/309 
  Verifying        : sssd-nfs-idmap-2.9.9-3.el9.x86_64                                                                                                                                308/309 
  Verifying        : sssd-nfs-idmap-2.9.8-4.el9_8.1.x86_64                                                                                                                            309/309 

Upgraded:
  dbus-libs-1:1.12.20-10.el9.x86_64                  krb5-libs-1.21.1-10.el9_9.2.x86_64                 libldb-4.24.5-2.el9.x86_64                libsss_certmap-2.9.9-3.el9.x86_64        
  libsss_idmap-2.9.9-3.el9.x86_64                    libsss_nss_idmap-2.9.9-3.el9.x86_64                libsss_sudo-2.9.9-3.el9.x86_64            libtalloc-2.4.4-1.el9.x86_64             
  libtdb-1.4.15-1.el9.x86_64                         libwbclient-4.24.5-2.el9.x86_64                    openldap-2.6.13-1.el9.x86_64              openssl-1:3.5.9-1.el9_9.x86_64           
  openssl-devel-1:3.5.9-1.el9_9.x86_64               openssl-fips-provider-1:3.5.9-1.el9_9.x86_64       openssl-libs-1:3.5.9-1.el9_9.x86_64       policycoreutils-3.6-9.el9.x86_64         
  python3-policycoreutils-3.6-9.el9.noarch           samba-client-libs-4.24.5-2.el9.x86_64              samba-common-4.24.5-2.el9.noarch          selinux-policy-38.1.86-1.el9.noarch      
  selinux-policy-targeted-38.1.86-1.el9.noarch       sssd-client-2.9.9-3.el9.x86_64                     sssd-common-2.9.9-3.el9.x86_64            sssd-kcm-2.9.9-3.el9.x86_64              
  sssd-nfs-idmap-2.9.9-3.el9.x86_64                 
Installed:
  389-ds-base-2.9.0-5.el9_9.x86_64                              389-ds-base-libs-2.9.0-5.el9_9.x86_64                       abattis-cantarell-fonts-0.301-4.el9.noarch                      
  adobe-source-code-pro-fonts-2.030.1.050-12.el9.1.noarch       adwaita-cursor-theme-40.1.1-3.el9.noarch                    adwaita-icon-theme-40.1.1-3.el9.noarch                          
  almalinux-logos-httpd-90.7-1.el9.noarch                       almalinux-logos-ipa-90.7-1.el9.noarch                       alsa-lib-1.2.16.1-1.el9.x86_64                                  
  apache-commons-cli-1.4-20.el9.noarch                          apache-commons-codec-1.15-10.el9.noarch                     apache-commons-io-1:2.8.0-12.el9.noarch                         
  apache-commons-lang3-3.12.0-10.el9.noarch                     apache-commons-logging-1.2-33.el9.noarch                    apache-commons-net-3.6-17.el9.noarch                            
  apr-1.7.0-12.el9_3.x86_64                                     apr-util-1.6.1-23.el9_8.1.x86_64                            apr-util-bdb-1.6.1-23.el9_8.1.x86_64                            
  apr-util-openssl-1.6.1-23.el9_8.1.x86_64                      at-spi2-atk-2.38.0-4.el9.x86_64                             at-spi2-core-2.40.3-1.el9.x86_64                                
  atk-2.36.0-5.el9.x86_64                                       augeas-libs-1.14.1-3.el9.x86_64                             autofs-1:5.1.7-68.el9.x86_64                                    
  bash-completion-1:2.11-5.el9.noarch                           bind-libs-32:9.16.50-12.el9_9.1.x86_64                      bind-license-32:9.16.50-12.el9_9.1.noarch                       
  bind-utils-32:9.16.50-12.el9_9.1.x86_64                       bluez-libs-5.87+1.git30db66dc971b-1.el9_8.x86_64            cairo-1.17.4-7.el9.x86_64                                       
  cairo-gobject-1.17.4-7.el9.x86_64                             certmonger-0.79.21-1.el9.x86_64                             colord-libs-1.4.5-6.el9_6.x86_64                                
  copy-jdk-configs-4.0-3.el9.noarch                             cups-libs-1:2.3.3op2-39.el9_8.x86_64                        cyrus-sasl-gssapi-2.1.27-22.el9.x86_64                          
  cyrus-sasl-md5-2.1.27-22.el9.x86_64                           cyrus-sasl-plain-2.1.27-22.el9.x86_64                       dbus-tools-1:1.12.20-10.el9.x86_64                              
  dconf-0.40.0-6.el9.x86_64                                     ecj-1:4.20-17.el9.noarch                                    fdk-aac-free-2.0.0-8.el9.x86_64                                 
  fftw-libs-single-3.3.8-14.el9.x86_64                          flac-libs-1.3.3-10.el9_2.1.x86_64                           fontawesome-fonts-1:4.7.0-13.el9.noarch                         
  fontconfig-2.14.0-2.el9_1.x86_64                              freetype-2.10.4-10.el9_5.x86_64                             fribidi-1.0.10-6.el9.2.x86_64                                   
  fstrm-0.6.1-3.el9.x86_64                                      gdk-pixbuf2-2.42.6-6.el9_8.1.x86_64                         gdk-pixbuf2-modules-2.42.6-6.el9_8.1.x86_64                     
  glib-networking-2.68.3-3.el9_9.1.x86_64                       graphite2-1.3.14-9.el9.x86_64                               gsettings-desktop-schemas-40.0-8.el9_7.x86_64                   
  gsm-1.0.19-6.el9.x86_64                                       gstreamer1-1.22.12-3.el9_9.1.x86_64                         gtk-update-icon-cache-3.24.31-11.el9.x86_64                     
  gtk3-3.24.31-11.el9.x86_64                                    harfbuzz-2.7.4-10.el9.x86_64                                hicolor-icon-theme-0.17-13.el9.noarch                           
  httpcomponents-client-4.5.13-7.el9.noarch                     httpcomponents-core-4.4.13-11.el9.noarch                    httpd-2.4.62-13.el9_8.9.x86_64                                  
  httpd-core-2.4.62-13.el9_8.9.x86_64                           httpd-filesystem-2.4.62-13.el9_8.9.noarch                   httpd-tools-2.4.62-13.el9_8.9.x86_64                            
  idm-jss-5.7.0-1.el9.x86_64                                    idm-jss-tomcat-5.7.0-1.el9.x86_64                           idm-ldapjdk-5.6.0-1.el9.noarch                                  
  idm-pki-acme-11.7.1-2.el9_9.noarch                            idm-pki-base-11.7.1-2.el9_9.noarch                          idm-pki-ca-11.7.1-2.el9_9.noarch                                
  idm-pki-java-11.7.1-2.el9_9.noarch                            idm-pki-kra-11.7.1-2.el9_9.noarch                           idm-pki-server-11.7.1-2.el9_9.noarch                            
  idm-pki-tools-11.7.1-2.el9_9.x86_64                           ipa-client-4.13.4-1.el9_9.1.x86_64                          ipa-client-common-4.13.4-1.el9_9.1.noarch                       
  ipa-common-4.13.4-1.el9_9.1.noarch                            ipa-healthcheck-core-0.19-1.el9.noarch                      ipa-selinux-4.13.4-1.el9_9.1.noarch                             
  ipa-server-4.13.4-1.el9_9.1.x86_64                            ipa-server-common-4.13.4-1.el9_9.1.noarch                   jakarta-activation-1.2.2-8.el9.noarch                           
  jakarta-annotations-1.3.5-16.el9.noarch                       java-17-openjdk-1:17.0.21.1.2-2.2.el9.alma.1.x86_64         java-17-openjdk-devel-1:17.0.21.1.2-2.2.el9.alma.1.x86_64       
  java-17-openjdk-headless-1:17.0.21.1.2-2.2.el9.alma.1.x86_64  javapackages-filesystem-6.4.0-1.el9.noarch                  javapackages-tools-6.4.0-1.el9.noarch                           
  jaxb-api-2.3.3-5.el9.noarch                                   jbigkit-libs-2.1-23.el9.x86_64                              jboss-jaxrs-2.0-api-1.0.0-16.el9.noarch                         
  jboss-logging-3.4.1-9.el9.noarch                              jboss-logging-tools-2.2.1-7.el9.noarch                      jdeparser-2.0.3-12.el9.noarch                                   
  krb5-pkinit-1.21.1-10.el9_9.2.x86_64                          krb5-server-1.21.1-10.el9_9.2.x86_64                        krb5-workstation-1.21.1-10.el9_9.2.x86_64                       
  lcms2-2.12-3.el9.x86_64                                       libX11-1.8.12-1.el9_9.1.x86_64                              libX11-common-1.8.12-1.el9_9.1.noarch                           
  libXau-1.0.9-8.el9.x86_64                                     libXcomposite-0.4.5-7.el9.x86_64                            libXcursor-1.2.0-7.el9.x86_64                                   
  libXdamage-1.1.5-7.el9.x86_64                                 libXext-1.3.4-8.el9.x86_64                                  libXfixes-5.0.3-16.el9.x86_64                                   
  libXft-2.3.3-8.el9.x86_64                                     libXi-1.7.10-8.el9_9.3.x86_64                               libXinerama-1.1.4-10.el9.x86_64                                 
  libXrandr-1.5.2-8.el9.x86_64                                  libXrender-0.9.10-17.el9_9.1.x86_64                         libXtst-1.2.3-16.el9_9.1.x86_64                                 
  libasyncns-0.8-22.el9.x86_64                                  libcanberra-0.30-27.el9.x86_64                              libcanberra-gtk3-0.30-27.el9.x86_64                             
  libdb-utils-5.3.28-57.el9_6.x86_64                            libepoxy-1.5.5-4.el9.x86_64                                 libfontenc-1.1.3-17.el9.x86_64                                  
  libgusb-0.3.8-2.el9.x86_64                                    libipa_hbac-2.9.9-3.el9.x86_64                              libjose-14-1.el9.x86_64                                         
  libjpeg-turbo-2.0.90-7.el9.x86_64                             libkadm5-1.21.1-10.el9_9.2.x86_64                           libldac-2.0.2.3-10.el9.x86_64                                   
  libmaxminddb-1.5.2-4.el9.x86_64                               libnsl2-2.0.0-1.el9.x86_64                                  libogg-2:1.3.4-6.el9.x86_64                                     
  libpng-2:1.6.37-17.el9.x86_64                                 libproxy-0.4.15-35.el9.x86_64                               libproxy-webkitgtk4-0.4.15-35.el9.x86_64                        
  libsbc-1.4-10.el9.x86_64                                      libsndfile-1.0.31-10.el9.x86_64                             libsoup-2.72.0-17.el9_9.6.x86_64                                
  libsss_autofs-2.9.9-3.el9.x86_64                              libstemmer-0-18.585svn.el9.x86_64                           libtiff-4.4.0-18.el9_8.1.x86_64                                 
  libtracker-sparql-3.1.2-3.el9_1.x86_64                        libuv-1:1.42.0-2.el9_4.x86_64                               libvorbis-1:1.3.7-5.el9.x86_64                                  
  libwayland-client-1.21.0-1.el9.x86_64                         libwayland-cursor-1.21.0-1.el9.x86_64                       libwayland-egl-1.21.0-1.el9.x86_64                              
  libwebp-1.2.0-8.el9_3.x86_64                                  libxcb-1.13.1-9.el9.x86_64                                  libxkbcommon-1.0.3-4.el9.x86_64                                 
  libxslt-1.1.34-16.el9.x86_64                                  lksctp-tools-1.0.19-3.el9_4.x86_64                          lua-5.4.4-4.el9.x86_64                                          
  lua-posix-35.0-8.el9.x86_64                                   mailcap-2.1.49-5.el9.noarch                                 mkfontscale-1.2.1-3.el9.x86_64                                  
  mod_auth_gssapi-1.6.3-7.el9.x86_64                            mod_http2-2.0.26-7.el9_9.1.x86_64                           mod_lookup_identity-1.0.0-15.el9.x86_64                         
  mod_lua-2.4.62-13.el9_8.9.x86_64                              mod_session-2.4.62-13.el9_8.9.x86_64                        mod_ssl-1:2.4.62-13.el9_8.9.x86_64                              
  nspr-4.39.0-5.el9_6.x86_64                                    nss-3.124.0-5.el9_6.x86_64                                  nss-softokn-3.124.0-5.el9_6.x86_64                              
  nss-softokn-freebl-3.124.0-5.el9_6.x86_64                     nss-sysinit-3.124.0-5.el9_6.x86_64                          nss-tools-3.124.0-5.el9_6.x86_64                                
  nss-util-3.124.0-5.el9_6.x86_64                               oddjob-0.34.7-7.el9.x86_64                                  oddjob-mkhomedir-0.34.7-7.el9.x86_64                            
  open-sans-fonts-1.10-16.el9.noarch                            openldap-clients-2.6.13-1.el9.x86_64                        openssl-perl-1:3.5.9-1.el9_9.x86_64                             
  opus-1.3.1-10.el9.x86_64                                      pango-1.48.7-4.el9.x86_64                                   pipewire-1.4.11-1.1.el9_9.x86_64                                
  pipewire-alsa-1.4.11-1.1.el9_9.x86_64                         pipewire-jack-audio-connection-kit-1.4.11-1.1.el9_9.x86_64  pipewire-jack-audio-connection-kit-libs-1.4.11-1.1.el9_9.x86_64 
  pipewire-libs-1.4.11-1.1.el9_9.x86_64                         pipewire-pulseaudio-1.4.11-1.1.el9_9.x86_64                 pixman-0.40.0-6.el9_3.x86_64                                    
  pki-jackson-annotations-2.21-1.el9_8.noarch                   pki-jackson-core-2.21.6-1.el9_9.1.noarch                    pki-jackson-databind-2.21.6-1.el9_9.1.noarch                    
  pki-jackson-jaxrs-json-provider-2.21.6-1.el9_9.noarch         pki-jackson-jaxrs-providers-2.21.6-1.el9_9.noarch           pki-jackson-module-jaxb-annotations-2.21.6-1.el9_9.noarch       
  pki-resteasy-client-3.0.26-20.el9_9.1.noarch                  pki-resteasy-core-3.0.26-20.el9_9.1.noarch                  pki-resteasy-jackson2-provider-3.0.26-20.el9_9.1.noarch         
  pki-resteasy-servlet-initializer-3.0.26-20.el9_9.1.noarch     policycoreutils-python-utils-3.6-9.el9.noarch               publicsuffix-list-20210518-3.el9.noarch                         
  pulseaudio-libs-15.0-3.el9.x86_64                             python3-argcomplete-1.12.0-5.el9.noarch                     python3-augeas-0.5.0-25.el9.noarch                              
  python3-cffi-1.14.5-5.el9.x86_64                              python3-cryptography-36.0.1-5.el9_6.x86_64                  python3-decorator-4.4.2-6.el9.noarch                            
  python3-dns-2.6.1-3.el9.noarch                                python3-gssapi-1.6.9-5.el9.x86_64                           python3-idm-pki-11.7.1-2.el9_9.noarch                           
  python3-ipaclient-4.13.4-1.el9_9.1.noarch                     python3-ipalib-4.13.4-1.el9_9.1.noarch                      python3-ipaserver-4.13.4-1.el9_9.1.noarch                       
  python3-jwcrypto-1.6.1-1.el9_9.noarch                         python3-kdcproxy-1.1.0-1.el9.noarch                         python3-ldap-3.4.7-1.el9.x86_64                                 
  python3-lib389-2.9.0-5.el9_9.noarch                           python3-libipa_hbac-2.9.9-3.el9.x86_64                      python3-lxml-4.6.5-3.el9_8.1.x86_64                             
  python3-mod_wsgi-4.7.1-12.el9_6.x86_64                        python3-netaddr-0.10.1-3.el9.noarch                         python3-ply-3.11-14.el9.noarch                                  
  python3-psutil-5.8.0-12.el9.x86_64                            python3-pyasn1-0.6.4-1.el9.noarch                           python3-pyasn1-modules-0.6.4-1.el9.noarch                       
  python3-pycparser-2.20-6.el9.noarch                           python3-pyusb-1.0.2-13.el9.noarch                           python3-qrcode-8.0-2.el9.noarch                                 
  python3-sss-2.9.9-3.el9.x86_64                                python3-sss-murmur-2.9.9-3.el9.x86_64                       python3-sssdconfig-2.9.9-3.el9.noarch                           
  python3-yubico-1.3.3-7.el9.noarch                             rtkit-0.11-29.el9.x86_64                                    samba-core-libs-4.24.5-2.el9.x86_64                             
  samba-ndr-libs-4.24.5-2.el9.x86_64                            slapi-nis-0.60.0-5.el9_3.x86_64                             slf4j-1.7.30-16.el9.noarch                                      
  slf4j-jdk14-1.7.30-16.el9.noarch                              softhsm-2.6.1-11.el9.x86_64                                 sound-theme-freedesktop-0.8-17.el9.noarch                       
  sscg-4.0.3-2.el9.x86_64                                       sssd-common-pac-2.9.9-3.el9.x86_64                          sssd-dbus-2.9.9-3.el9.x86_64                                    
  sssd-idp-2.9.9-3.el9.x86_64                                   sssd-ipa-2.9.9-3.el9.x86_64                                 sssd-krb5-2.9.9-3.el9.x86_64                                    
  sssd-krb5-common-2.9.9-3.el9.x86_64                           sssd-passkey-2.9.9-3.el9.x86_64                             sssd-tools-2.9.9-3.el9.x86_64                                   
  tomcat-1:9.0.121-3.el9_9.noarch                               tomcat-el-3.0-api-1:9.0.121-3.el9_9.noarch                  tomcat-jsp-2.3-api-1:9.0.121-3.el9_9.noarch                     
  tomcat-lib-1:9.0.121-3.el9_9.noarch                           tomcat-servlet-4.0-api-1:9.0.121-3.el9_9.noarch             tracker-3.1.2-3.el9_1.x86_64                                    
  ttmkfdir-3.0.9-65.el9.x86_64                                  tzdata-java-2026f-1.el9_9.noarch                            webkit2gtk3-jsc-2.54.3-1.el9_9.x86_64                           
  webrtc-audio-processing-0.3.1-8.el9.x86_64                    wireplumber-0.5.12-1.el9.x86_64                             wireplumber-libs-0.5.12-1.el9.x86_64                            
  words-3.0-39.el9.noarch                                       xkeyboard-config-2.33-2.el9.noarch                          xml-common-0.6.3-58.el9.noarch                                  
  xml-commons-apis-1.4.01-39.el9.noarch                         xml-commons-resolver-1.2-42.el9.noarch                      xorg-x11-fonts-Type1-7.5-33.el9.noarch                          

Complete!
[root@ipa ~]#
```

Запускаем скрипт установки ipa-server:

```
[root@ipa ~]# 
[root@ipa ~]# ipa-server-install

The log file for this installation can be found in /var/log/ipaserver-install.log
==============================================================================
This program will set up the IPA Server.
Version 4.13.4

This includes:
  * Configure a stand-alone CA (dogtag) for certificate management
  * Configure the NTP client (chronyd)
  * Create and configure an instance of Directory Server
  * Create and configure a Kerberos Key Distribution Center (KDC)
  * Configure Apache (httpd)
  * Configure SID generation
  * Configure the KDC to enable PKINIT

To accept the default shown in brackets, press the Enter key.

Do you want to configure integrated DNS (BIND)? [no]: no

Enter the fully qualified domain name of the computer
on which you're setting up server software. Using the form
<hostname>.<domainname>
Example: master.example.com


Server host name [ipa.otus.lan]: 

The domain name has been determined based on the host name.

Please confirm the domain name [otus.lan]: 

The kerberos protocol requires a Realm name to be defined.
This is typically the domain name converted to uppercase.

Please provide a realm name [OTUS.LAN]: 
Certain directory server operations require an administrative user.
This user is referred to as the Directory Manager and has full access
to the Directory for system management tasks and will be added to the
instance of directory server created for IPA.
The password must be at least 8 characters long.

Directory Manager password: 
Password (confirm): 

The IPA server requires an administrative user, named 'admin'.
This user is a regular system account used for IPA server administration.

IPA admin password: 
Password (confirm): 

Invalid IP address 127.0.1.1 for ipa.otus.lan: cannot use loopback IP address 127.0.1.1
Trust is configured but no NetBIOS domain name found, setting it now.
Enter the NetBIOS name for the IPA domain.
Only up to 15 uppercase ASCII letters, digits and dashes are allowed.
Example: EXAMPLE.


NetBIOS domain name [OTUS]: 

Do you want to configure chrony with NTP server or pool address? [no]: no

The IPA Master Server will be configured with:
Hostname:       ipa.otus.lan
IP address(es): 192.168.57.10
Domain name:    otus.lan
Realm name:     OTUS.LAN

The CA will be configured with:
Subject DN:   CN=Certificate Authority,O=OTUS.LAN
Subject base: O=OTUS.LAN
Chaining:     self-signed

Continue to configure the system with these values? [no]: yes

The following operations may take some minutes to complete.
Please wait until the prompt is returned.

Disabled p11-kit-proxy
Synchronizing time
No SRV records of NTP servers found and no NTP server or pool address was provided.
Using default chrony configuration.
Attempting to sync time with chronyc.
Time synchronization was successful.
Configuring directory server (dirsrv). Estimated time: 30 seconds
  [1/44]: creating directory server instance
Validate installation settings ...
Create file system structures ...
Perform SELinux labeling ...
Create database backend: dc=otus,dc=lan ...
Perform post-installation tasks ...
  [2/44]: tune ldbm plugin
  [3/44]: adding default schema
  [4/44]: enabling memberof plugin
  [5/44]: enabling winsync plugin
  [6/44]: configure password logging
  [7/44]: configuring replication version plugin
  [8/44]: enabling IPA enrollment plugin
  [9/44]: configuring krbPrincipalMatch plugin
  [10/44]: configuring uniqueness plugin
  [11/44]: configuring uuid plugin
  [12/44]: configuring modrdn plugin
  [13/44]: configuring DNS plugin
  [14/44]: enabling entryUSN plugin
  [15/44]: configuring lockout plugin
  [16/44]: configuring graceperiod plugin
  [17/44]: configuring topology plugin
  [18/44]: creating indices
  [19/44]: enabling referential integrity plugin
  [20/44]: configuring certmap.conf
  [21/44]: configure new location for managed entries
  [22/44]: configure dirsrv ccache and keytab
  [23/44]: enabling SASL mapping fallback
  [24/44]: restarting directory server
  [25/44]: adding sasl mappings to the directory
  [26/44]: adding default layout
  [27/44]: adding delegation layout
  [28/44]: creating container for managed entries
  [29/44]: configuring user private groups
  [30/44]: configuring netgroups from hostgroups
  [31/44]: creating default Sudo bind user
  [32/44]: creating default Auto Member layout
  [33/44]: adding range check plugin
  [34/44]: creating default HBAC rule allow_all
  [35/44]: adding entries for topology management
  [36/44]: initializing group membership
  [37/44]: adding master entry
  [38/44]: initializing domain level
  [39/44]: configuring Posix uid/gid generation
  [40/44]: adding replication acis
  [41/44]: activating sidgen plugin
  [42/44]: activating extdom plugin
  [43/44]: configuring directory to start on boot
  [44/44]: restarting directory server
Done configuring directory server (dirsrv).
Configuring Kerberos KDC (krb5kdc)
  [1/11]: adding kerberos container to the directory
  [2/11]: configuring KDC
  [3/11]: initialize kerberos container
  [4/11]: adding default ACIs
  [5/11]: creating a keytab for the directory
  [6/11]: creating a keytab for the machine
  [7/11]: adding the password extension to the directory
  [8/11]: creating anonymous principal
  [9/11]: starting the KDC
  [10/11]: configuring KDC to start on boot
  [11/11]: enable PAC ticket signature support
Done configuring Kerberos KDC (krb5kdc).
Configuring kadmin
  [1/2]: starting kadmin 
  [2/2]: configuring kadmin to start on boot
Done configuring kadmin.
Configuring ipa-custodia
  [1/5]: Making sure custodia container exists
  [2/5]: Generating ipa-custodia config file
  [3/5]: Generating ipa-custodia keys
  [4/5]: starting ipa-custodia 
  [5/5]: configuring ipa-custodia to start on boot
Done configuring ipa-custodia.
Configuring certificate server (pki-tomcatd). Estimated time: 3 minutes
  [1/32]: configuring certificate server instance
  [2/32]: stopping certificate server instance to update CS.cfg
  [3/32]: backing up CS.cfg
  [4/32]: Add ipa-pki-wait-running
Set start up timeout of pki-tomcatd service to 90 seconds
  [5/32]: secure AJP connector
  [6/32]: reindex attributes
  [7/32]: exporting Dogtag certificate store pin
  [8/32]: disabling nonces
  [9/32]: set up CRL publishing
  [10/32]: enable PKIX certificate path discovery and validation
  [11/32]: authorizing RA to modify profiles
  [12/32]: authorizing RA to manage lightweight CAs
  [13/32]: Ensure lightweight CAs container exists
  [14/32]: Enable lightweight CA monitor
  [15/32]: Ensuring backward compatibility
  [16/32]: updating IPA configuration
  [17/32]: starting certificate server instance
  [18/32]: configure certmonger for renewals
  [19/32]: requesting RA certificate from CA
  [20/32]: publishing the CA certificate
  [21/32]: adding RA agent as a trusted user
  [22/32]: configure certificate renewals
  [23/32]: Configure HTTP to proxy connections
  [24/32]: enabling CA instance
  [25/32]: importing IPA certificate profiles
Getting PKI server info from /pki/v2/info
Getting PKI server info from /pki/v2/info
Getting PKI server info from /pki/v2/info
Getting PKI server info from /pki/v2/info
Getting PKI server info from /pki/v2/info
  [26/32]: migrating certificate profiles to LDAP
  [27/32]: adding default CA ACL
  [28/32]: adding 'ipa' CA entry
Getting PKI server info from /pki/v2/info
  [29/32]: Recording random serial number state
  [30/32]: Recording HSM configuration state
  [31/32]: configuring certmonger renewal for lightweight CAs
  [32/32]: deploying ACME service
Done configuring certificate server (pki-tomcatd).
Configuring directory server (dirsrv)
  [1/3]: configuring TLS for DS instance
  [2/3]: adding CA certificate entry
  [3/3]: restarting directory server
Done configuring directory server (dirsrv).
Configuring ipa-otpd
  [1/2]: starting ipa-otpd 
  [2/2]: configuring ipa-otpd to start on boot
Done configuring ipa-otpd.
Configuring the web interface (httpd)
  [1/21]: stopping httpd
  [2/21]: backing up ssl.conf
  [3/21]: configuring mod_ssl certificate paths
  [4/21]: setting mod_ssl protocol list
  [5/21]: configuring mod_ssl log directory
  [6/21]: disabling mod_ssl OCSP
  [7/21]: adding URL rewriting rules
  [8/21]: configuring httpd
Nothing to do for configure_httpd_wsgi_conf
  [9/21]: setting up httpd keytab
  [10/21]: configuring Gssproxy
  [11/21]: setting up ssl
  [12/21]: configure certmonger for renewals
  [13/21]: publish CA cert
  [14/21]: clean up any existing httpd ccaches
  [15/21]: enable ccache sweep
  [16/21]: configuring SELinux for httpd
  [17/21]: create KDC proxy config
  [18/21]: enable KDC proxy
  [19/21]: starting httpd
  [20/21]: configuring httpd to start on boot
  [21/21]: enabling oddjobd
Done configuring the web interface (httpd).
Configuring Kerberos KDC (krb5kdc)
  [1/1]: installing X509 Certificate for PKINIT
Done configuring Kerberos KDC (krb5kdc).
Applying LDAP updates
Upgrading IPA:. Estimated time: 1 minute 30 seconds
  [1/10]: stopping directory server
  [2/10]: saving configuration
  [3/10]: disabling listeners
  [4/10]: enabling DS global lock
  [5/10]: disabling Schema Compat
  [6/10]: starting directory server
  [7/10]: upgrading server
dnaRemoteBindMethod is set on the global DNA entry already.
dnaRemoteBindMethod is set on the global DNA entry already.
  [8/10]: stopping directory server
  [9/10]: restoring configuration
  [10/10]: starting directory server
Done.
Restarting the KDC
Configuring SID generation
  [1/8]: adding RID bases
  [2/8]: creating samba domain object
  [3/8]: adding admin(group) SIDs
  [4/8]: updating Kerberos config
'dns_lookup_kdc' already set to 'true', nothing to do.
  [5/8]: activating sidgen task
  [6/8]: restarting Directory Server to take MS PAC and LDAP plugins changes into account
  [7/8]: adding fallback group
  [8/8]: adding SIDs to existing users and groups
This step may take considerable amount of time, please wait..
Done.
Configuring client side components
This program will set up IPA client.
Version 4.13.4

Using existing certificate '/etc/ipa/ca.crt'.
Client hostname: ipa.otus.lan
Realm: OTUS.LAN
DNS Domain: otus.lan
IPA Server: ipa.otus.lan
BaseDN: dc=otus,dc=lan

Configured /etc/sssd/sssd.conf
Systemwide CA database updated.
Adding SSH public key from /etc/ssh/ssh_host_rsa_key.pub
Adding SSH public key from /etc/ssh/ssh_host_ecdsa_key.pub
Adding SSH public key from /etc/ssh/ssh_host_ed25519_key.pub
Could not update DNS SSHFP records.
SSSD enabled
Configured /etc/openldap/ldap.conf
Configured /etc/ssh/ssh_config
Configured /etc/ssh/sshd_config.d/04-ipa.conf
Configuring otus.lan as NIS domain.
Client configuration complete.
The ipa-client-install command was successful

Invalid IP address fe80::a00:27ff:fe81:367f for ipa.otus.lan.: cannot use link-local IP address fe80::a00:27ff:fe81:367f
Invalid IP address fe80::1250:d0ab:96d8:17c9 for ipa.otus.lan.: cannot use link-local IP address fe80::1250:d0ab:96d8:17c9
Invalid IP address fe80::a00:27ff:fe81:367f for ipa.otus.lan.: cannot use link-local IP address fe80::a00:27ff:fe81:367f
Invalid IP address fe80::1250:d0ab:96d8:17c9 for ipa.otus.lan.: cannot use link-local IP address fe80::1250:d0ab:96d8:17c9
Please add records in this file to your DNS system: /tmp/ipa.system.records.44sju6kt.db
Enabling and restarting the IPA service
==============================================================================
Setup complete

Next steps:
	1. You must make sure these network ports are open:
		TCP Ports:
		  * 80, 443: HTTP/HTTPS
		  * 389, 636: LDAP/LDAPS
		  * 88, 464: kerberos
		  * 53: bind
		UDP Ports:
		  * 88, 464: kerberos
		  * 53: bind
		  * 123: ntp

	2. You can now obtain a kerberos ticket using the command: 'kinit admin'
	   This ticket will allow you to use the IPA tools (e.g., ipa user-add)
	   and the web user interface.

Be sure to back up the CA certificates stored in /root/cacert.p12
These files are required to create replicas. The password for these
files is the Directory Manager password
The ipa-server-install command was successful
[root@ipa ~]# 
```

Проверяем выдачу билета сервером:

```
[root@ipa ~]# kinit admin
Password for admin@OTUS.LAN: 
[root@ipa ~]# 
[root@ipa ~]# klist
Ticket cache: KCM:0
Default principal: admin@OTUS.LAN

Valid starting       Expires              Service principal
12/02/2026 17:31:36  12/03/2026 17:14:46  krbtgt/OTUS.LAN@OTUS.LAN
[root@ipa ~]# 
[root@ipa ~]# date
Wed Dec  2 05:32:10 PM MSK 2026
[root@ipa ~]#
[root@ipa ~]# kdestroy
[root@ipa ~]#
[root@ipa ~]# klist
klist: Credentials cache 'KCM:0' not found
[root@ipa ~]#
```


freeIPA
Заходим на WEB-интерфейс FreeIPA сервера:



<img width="1281" height="683" alt="изображение" src="https://github.com/user-attachments/assets/a7413c8c-482d-4af4-8d2e-97b7b45e4dec" />


<img width="1281" height="687" alt="изображение" src="https://github.com/user-attachments/assets/af567fd7-17a4-49c5-a298-f182a25260df" />


3. Производим провизионинг клиентских ВМ

Ниже приведён 

```
[admin_insta11@mv334 ldap_lab]$ tree
.
├── ansible
│   ├── hosts
│   ├── provision.yml
│   └── templates
│       └── hosts.j2
└── Vagrantfile

2 directories, 4 files
[admin_insta11@mv334 ldap_lab]$
[admin_insta11@mv334 ldap_lab]$ cat ansible/hosts 
[clients]
client1.otus.lan ansible_host=192.168.57.11 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/client1.otus.lan/virtualbox/private_key
client2.otus.lan ansible_host=192.168.57.12 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/client2.otus.lan/virtualbox/private_key
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ cat ansible/provision.yml 
- name: Base set up
  hosts: all
  #Выполнять действия от root-пользователя
  become: yes
  tasks:
  #Установка текстового редактора Vim и chrony
  - name: install softs on CentOS
    yum:
      name:
        - vim
        - chrony
      state: present
      update_cache: true
  
  # Собираем данные по запущенным сервисам
  - name: gather service facts
    service_facts:
    
  #Отключение firewalld и удаление его из автозагрузки, если firewalld есть среди сервисов
  - name: disable firewalld
    service:
      name: firewalld
      state: stopped
      enabled: false
    when: "'firewalld.service' in services"
  
  #Отключение SElinux из автозагрузки
  #Будет применено после перезагрузки
  - name: disable SElinux
    selinux:
      state: disabled
  
  #Отключение SElinux до перезагрузки
  - name: disable SElinux now
    shell: setenforce 0

  #Установка временной зоны Европа/Москва    
  - name: Set up timezone
    timezone:
      name: "Europe/Moscow"
  
  #Запуск службы Chrony, добавление её в автозагрузку
  - name: enable chrony
    service:
      name: chronyd
      state: restarted
      enabled: true
  
  #Копирование файла /etc/hosts c правами root:root 0644
  - name: change /etc/hosts
    template:
      src: hosts.j2
      dest: /etc/hosts
      owner: root
      group: root
      mode: 0644
  
  #Установка клиента Freeipa
  - name: install module ipa-client
    yum:
      name:
        - freeipa-client
      state: present
      update_cache: true
  
  #Запуск скрипта добавления хоста к серверу
  - name: add host to ipa-server
    shell: echo -e "yes\nyes" | ipa-client-install --mkhomedir --domain=OTUS.LAN --server=ipa.otus.lan --no-ntp -p admin -w 87654321
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ cat ansible/templates/hosts.j2 
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.57.10 ipa.otus.lan ipa
192.168.57.11 client1.otus.lan client1
192.168.57.12 client2.otus.lan client2
[admin_insta11@mv334 ldap_lab]$
```

**Примечание:** в Almalinux firewalld оказался неустановленным. Поэтому задача по удалению firewalld была дополнена проверкой наличия firewalld, чтобы при его отсутствии весь playbook не завершался при ошибке.

После запуска playbook производится провизионинг клиентских ВМ:

```
[admin_insta11@mv334 ldap_lab]$ ansible-playbook -i ansible/hosts ansible/provision.yml 

PLAY [Base set up] ***************************************************************************************************************************************************************************

TASK [Gathering Facts] ***********************************************************************************************************************************************************************
ok: [client2.otus.lan]
ok: [client1.otus.lan]

TASK [install softs on CentOS] ***************************************************************************************************************************************************************
ok: [client2.otus.lan]
ok: [client1.otus.lan]

TASK [gather service facts] ******************************************************************************************************************************************************************
ok: [client2.otus.lan]
ok: [client1.otus.lan]

TASK [disable firewalld] *********************************************************************************************************************************************************************
skipping: [client1.otus.lan]
skipping: [client2.otus.lan]

TASK [disable SElinux] ***********************************************************************************************************************************************************************
[WARNING]: SELinux state temporarily changed from 'enforcing' to 'permissive'. State change will take effect next reboot.
changed: [client2.otus.lan]
changed: [client1.otus.lan]

TASK [disable SElinux now] *******************************************************************************************************************************************************************
changed: [client1.otus.lan]
changed: [client2.otus.lan]

TASK [Set up timezone] ***********************************************************************************************************************************************************************
changed: [client1.otus.lan]
changed: [client2.otus.lan]

TASK [enable chrony] *************************************************************************************************************************************************************************
changed: [client2.otus.lan]
changed: [client1.otus.lan]

TASK [change /etc/hosts] *********************************************************************************************************************************************************************
changed: [client1.otus.lan]
changed: [client2.otus.lan]

TASK [install module ipa-client] *************************************************************************************************************************************************************
changed: [client2.otus.lan]
changed: [client1.otus.lan]

TASK [add host to ipa-server] ****************************************************************************************************************************************************************
changed: [client2.otus.lan]
changed: [client1.otus.lan]

PLAY RECAP ***********************************************************************************************************************************************************************************
client1.otus.lan           : ok=10   changed=7    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0   
client2.otus.lan           : ok=10   changed=7    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0   

[admin_insta11@mv334 ldap_lab]$
```

## 3. Проверка работы SSO

Для проверки работы SSO:

1. на сервере ipa создаём пользователя otus-user (для создания пользователя сначала нужно получить билет для пользователя admin):

```
[root@ipa ~]# 
[root@ipa ~]# ipa user-add otus-user --first=Otus --last=User --password
ipa: ERROR: did not receive Kerberos credentials
[root@ipa ~]# 
[root@ipa ~]# kinit admin
Password for admin@OTUS.LAN: 
[root@ipa ~]# 
[root@ipa ~]# klist
Ticket cache: KCM:0
Default principal: admin@OTUS.LAN

Valid starting       Expires              Service principal
12/04/2026 01:29:01  12/05/2026 00:57:05  krbtgt/OTUS.LAN@OTUS.LAN
[root@ipa ~]# 
[root@ipa ~]# ipa user-add otus-user --first=Otus --last=User --password
Password: 
Enter Password again to verify: 
----------------------
Added user "otus-user"
----------------------
  User login: otus-user
  First name: Otus
  Last name: User
  Full name: Otus User
  Display name: Otus User
  Initials: OU
  Home directory: /home/otus-user
  GECOS: Otus User
  Login shell: /bin/sh
  Principal name: otus-user@OTUS.LAN
  Principal alias: otus-user@OTUS.LAN
  User password expiration: 20261203222928Z
  Email address: otus-user@otus.lan
  UID: 789000003
  GID: 789000003
  Password: True
  Member of groups: ipausers
  Kerberos keys available: True
[root@ipa ~]# 
```
2.  заходим на client1, получаем билет для пользователя otus-user (при первом заходе пользователя otus-user требуется сменить пароль) и заходим по SSH уже без пароля на client2 и на ipa сервер. Видно, что у разных пользователей root и vagrant на client1 разные кеши паролей, для получения билета для пользователя otus-user нужно делать kinit под каждым пользователем, с которого планируется заходить:

```
[admin_insta11@mv334 ldap_lab]$ vagrant ssh client1.otus.lan
Last login: Wed Dec  2 18:29:41 2026 from 192.168.57.1
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ sudo -i
[root@client1 ~]# 
[root@client1 ~]# kinit otus-user
Password for otus-user@OTUS.LAN: 
Password expired.  You must change it now.
Enter new password: 
Enter it again: 
[root@client1 ~]# 
[root@client1 ~]# klist
Ticket cache: KCM:0
Default principal: otus-user@OTUS.LAN

Valid starting       Expires              Service principal
12/04/2026 01:32:28  12/05/2026 00:59:31  krbtgt/OTUS.LAN@OTUS.LAN
[root@client1 ~]# 
[root@client1 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.57.10 ipa.otus.lan ipa
192.168.57.11 client1.otus.lan client1
192.168.57.12 client2.otus.lan client2
[root@client1 ~]# 
[root@client1 ~]# ssh otus-user@client2.otus.lan
[otus-user@client2 ~]$ klist
klist: Credentials cache 'KCM:789000003' not found
[otus-user@client2 ~]$ 
[otus-user@client2 ~]$ exit
logout
Connection to client2.otus.lan closed.
[root@client1 ~]# 
[root@client1 ~]# klist
Ticket cache: KCM:0
Default principal: otus-user@OTUS.LAN

Valid starting       Expires              Service principal
12/04/2026 01:32:28  12/05/2026 00:59:31  krbtgt/OTUS.LAN@OTUS.LAN
12/04/2026 01:49:18  12/05/2026 00:59:31  host/client2.otus.lan@OTUS.LAN
[root@client1 ~]# 
[root@client1 ~]# 
[root@client1 ~]# ssh otus-user@client2.otus.lan
Last login: Fri Dec  4 01:49:22 2026 from 192.168.57.11
[otus-user@client2 ~]$ 
[otus-user@client2 ~]$ klist
klist: Credentials cache 'KCM:789000003' not found
[otus-user@client2 ~]$ 
[otus-user@client2 ~]$ exit
logout
Connection to client2.otus.lan closed.
[root@client1 ~]# exit
logout
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ klist
klist: Credentials cache 'KCM:1000' not found
[vagrant@client1 ~]$  
[vagrant@client1 ~]$ ssh otus-user@client2.otus.lan
(otus-user@client2.otus.lan) Password: 
^С
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ kinit otus-user
Password for otus-user@OTUS.LAN: 
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ klist
Ticket cache: KCM:1000
Default principal: otus-user@OTUS.LAN

Valid starting       Expires              Service principal
12/04/2026 02:07:32  12/05/2026 01:33:07  krbtgt/OTUS.LAN@OTUS.LAN
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ ssh otus-user@client2.otus.lan
Last login: Fri Dec  4 01:55:34 2026 from 192.168.57.11
[otus-user@client2 ~]$ 
[otus-user@client2 ~]$ exit
logout
Connection to client2.otus.lan closed.
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ klist
Ticket cache: KCM:1000
Default principal: otus-user@OTUS.LAN

Valid starting       Expires              Service principal
12/04/2026 02:07:32  12/05/2026 01:33:07  krbtgt/OTUS.LAN@OTUS.LAN
12/04/2026 02:07:45  12/05/2026 01:33:07  host/client2.otus.lan@OTUS.LAN
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ ssh otus-user@ipa.otus.lan
Could not chdir to home directory /home/otus-user: No such file or directory
[otus-user@ipa /]$ 
[otus-user@ipa /]$ exit
logout
Connection to ipa.otus.lan closed.
[vagrant@client1 ~]$ 
[vagrant@client1 ~]$ klist
Ticket cache: KCM:1000
Default principal: otus-user@OTUS.LAN

Valid starting       Expires              Service principal
12/04/2026 02:07:45  12/05/2026 01:33:07  host/client2.otus.lan@OTUS.LAN
12/04/2026 02:07:32  12/05/2026 01:33:07  krbtgt/OTUS.LAN@OTUS.LAN
12/04/2026 02:09:26  12/05/2026 01:33:07  host/ipa.otus.lan@OTUS.LAN
[vagrant@client1 ~]$ 
```

# КОНЕЦ


## Заметки по поводу LDAP

TODO

