# Занятие 19.11.2026 "37. Сетевые пакеты. VLAN'ы. LACP"

Строим бонды и вланы

## Цель:

Научиться настраивать VLAN и LACP;

## Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


## Что нужно сделать?

в Office1 в тестовой подсети появляется сервера с доп интерфейсами и адресами
в internal сети testLAN:

    testClient1 - 10.10.10.254
    testClient2 - 10.10.10.254
    testServer1- 10.10.10.1
    testServer2- 10.10.10.1

Развести вланами:

testClient1 <-> testServer1  ,   testClient2 <-> testServer2

Между centralRouter и inetRouter "пробросить" 2 линка (общая inernal сеть) и объединить их в бонд, проверить работу c отключением интерфейсов.

# Решение

Ниже приведена схема лабораторной сети:

<img width="777" height="751" alt="изображение" src="https://github.com/user-attachments/assets/c8cadbb2-525a-43bd-9dd8-84447cb97064" />

Таблица IP-адресации интерфейсов хостов:


| Server      | IP and netmask      | Interface       |
|:---------------------------------------|:---------------|:-------------------------|
| inetRouter     |  192.168.255.1/30                     | Bond0 (eth1,eth2)         |
| centralRouter  | 192.168.255.2/30                      | Bond0 (eth1,eth2)         |       
|                | 192.168.255.9/30                      | eth3                      |
| office1Router  | 192.168.255.10/30                     | eth1                      |
|                | -                                     | eth2         |
|                | -                                     | eth3         |
|                | -                                     | eth4         |
|                | -                                     | eth5         |
| testClient1    | 10.10.10.254/24                       | eth1         |
| testServer1    | 10.10.10.1/24                       | eth1         |
| testClient2    | 10.10.10.253/24                       | eth1         |
| testServer2    | 10.10.10.2/24                       | eth1         |


## Создание ВМ средствами vagrant

Vagrantfile для создания лабораторного стенда приведён ниже:

```
# -*- mode: ruby -*-
# vim: set ft=ruby :
BOX_NAME_CENTOS = ENV['VAGRANT_BOX_CENTOS'] || 'centos/stream8'
BOX_NAME_UBUNTU = ENV['VAGRANT_BOX_UBUNTU'] || 'ubuntu/jammy64'


MACHINES = {
  :inetRouter => {
        :box_name => BOX_NAME_CENTOS,
        :vm_name => "inetRouter",
        :net => [
                   {adapter: 2, auto_config: false, virtualbox__intnet: "router-net"},
                   {adapter: 3, auto_config: false, virtualbox__intnet: "router-net"},
                   {ip: '192.168.56.10', adapter: 8},
                ]
  },
  :centralRouter => {
        :box_name => BOX_NAME_CENTOS,
        :vm_name => "centralRouter",
        :net => [
                   {adapter: 2, auto_config: false, virtualbox__intnet: "router-net"},
                   {adapter: 3, auto_config: false, virtualbox__intnet: "router-net"},
                   {ip: '192.168.255.9', adapter: 6, netmask: "255.255.255.252", virtualbox__intnet: "office1-central"},
                   {ip: '192.168.56.11', adapter: 8},
                ]
  },

  :office1Router => {
        :box_name => BOX_NAME_CENTOS,
        :vm_name => "office1Router",
        :net => [
                   {ip: '192.168.255.10', adapter: 2, netmask: "255.255.255.252", virtualbox__intnet: "office1-central"},
                   {adapter: 3, auto_config: false, virtualbox__intnet: "vlan1"},
                   {adapter: 4, auto_config: false, virtualbox__intnet: "vlan1"},
                   {adapter: 5, auto_config: false, virtualbox__intnet: "vlan2"},
                   {adapter: 6, auto_config: false, virtualbox__intnet: "vlan2"},
                   {ip: '192.168.56.20', adapter: 8},
                ]
  },

  :testClient1 => {
        :box_name => BOX_NAME_CENTOS,
        :vm_name => "testClient1",
        :net => [
                   {adapter: 2, auto_config: false, virtualbox__intnet: "testLAN"},
                   {ip: '192.168.56.21', adapter: 8},
                ]
  },

  :testServer1 => {
        :box_name => BOX_NAME_CENTOS,
        :vm_name => "testServer1",
        :net => [
                   {adapter: 2, auto_config: false, virtualbox__intnet: "testLAN"},
                   {ip: '192.168.56.22', adapter: 8},
            ]
  },

  :testClient2 => {
        :box_name => BOX_NAME_UBUNTU,
        :vm_name => "testClient2",
        :net => [
                   {adapter: 2, auto_config: false, virtualbox__intnet: "testLAN"},
                   {ip: '192.168.56.31', adapter: 8},
                ]
  },

  :testServer2 => {
        :box_name => BOX_NAME_UBUNTU,
        :vm_name => "testServer2",
        :net => [
                   {adapter: 2, auto_config: false, virtualbox__intnet: "testLAN"},
                   {ip: '192.168.56.32', adapter: 8},
                ]
  },

}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|
    
    config.vm.define boxname do |box|
   
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]
      box.vm.box_version = boxconfig[:box_version]

      config.vm.provider "virtualbox" do |v|
        v.memory = 1024
        v.cpus = 2
       end

      if boxconfig[:vm_name] == "testServer2"
       box.vm.provision "ansible" do |ansible|
        ansible.playbook = "ansible/provision.yml"
#        ansible.inventory_path = "ansible/hosts"
        ansible.host_key_checking = "false"
        ansible.become = "true"
        ansible.limit = "all"
       end
      end

      boxconfig[:net].each do |ipconf|
        box.vm.network "private_network", **ipconf
      end

      box.vm.provision "shell", inline: <<-SHELL
        mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
      SHELL
    end
  end
end
```

По сравнению с исходным Vagrantfile из методички в приведённом сделано несколько изменений:

1. Добавлена возможность в явном виде указывать название бокса Vagrant для создания виртуальных машин из командной строки - в том числе и из числа локально скачанных боксов Vagrant:

```
[admin_insta11@mv334 ospf_lab]$ vagrant box list
almalinux9-stand        (libvirt, 0)
almalinux9-stand-vb     (virtualbox, 0)
ubuntu-22.04-virtualbox (virtualbox, 0)
[admin_insta11@mv334 ospf_lab]$
```

2. Исправлена несовместимость синтаксиса RUBY 2 с новым синтаксисом RUBY 3, который используется в новых версиях vagrant 2.4.7.

В файле из методички было:

```
<...>
boxconfig[:net].each do |ipconf|
  box.vm.network "private_network", ipconf
end
<...>
```

Исправлено на:

```
<...>
boxconfig[:net].each do |ipconf|
  box.vm.network "private_network", **ipconf
end
<...>
```

При запуске vagrant создаются ВМ:

```
[admin_insta11@mv334 lacp_lab]$ VAGRANT_BOX_CENTOS=almalinux9-stand-vb VAGRANT_BOX_UBUNTU=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'inetRouter' up with 'virtualbox' provider...
Bringing machine 'centralRouter' up with 'virtualbox' provider...
Bringing machine 'office1Router' up with 'virtualbox' provider...
Bringing machine 'testClient1' up with 'virtualbox' provider...
Bringing machine 'testServer1' up with 'virtualbox' provider...
Bringing machine 'testClient2' up with 'virtualbox' provider...
Bringing machine 'testServer2' up with 'virtualbox' provider...
==> inetRouter: Importing base box 'almalinux9-stand-vb'...
==> inetRouter: Matching MAC address for NAT networking...
==> inetRouter: Setting the name of the VM: lacp_lab_inetRouter_1795876238721_80893
==> inetRouter: Clearing any previously set network interfaces...
==> inetRouter: Preparing network interfaces based on configuration...
    inetRouter: Adapter 1: nat
    inetRouter: Adapter 2: intnet
    inetRouter: Adapter 3: intnet
    inetRouter: Adapter 8: hostonly
==> inetRouter: Forwarding ports...
    inetRouter: 22 (guest) => 2222 (host) (adapter 1)
==> inetRouter: Running 'pre-boot' VM customizations...
==> inetRouter: Booting VM...
<...>
    testServer2: your host and reload your VM.
    testServer2: 
    testServer2: Guest Additions Version: 7.2.4
    testServer2: VirtualBox Version: 7.1
==> testServer2: Setting hostname...
==> testServer2: Configuring and enabling network interfaces...
==> testServer2: Mounting shared folders...
    testServer2: /home/admin_insta11/lacp_lab => /vagrant
==> testServer2: Running provisioner: ansible...
`playbook` does not exist on the host: /home/admin_insta11/lacp_lab/ansible/provision.yml
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ vagrant status
Current machine states:

inetRouter                running (virtualbox)
centralRouter             running (virtualbox)
office1Router             running (virtualbox)
testClient1               running (virtualbox)
testServer1               running (virtualbox)
testClient2               running (virtualbox)
testServer2               running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
[admin_insta11@mv334 lacp_lab]$ 
```


#### На все ВМ устанавливаем пакеты

На inetRouter (на всех остальных ВМ аналогично - не приводится):

```
[admin_insta11@mv334 lacp_lab]$ vagrant ssh inetRouter
[vagrant@inetRouter ~]$ 
[vagrant@inetRouter ~]$ sudo -i
[root@inetRouter ~]# 
[root@inetRouter ~]# yum install -y vim traceroute tcpdump net-tools
<...>      

Complete!
[root@inetRouter ~]# 
```

## 1. Конфигурируем в общей локальной сети "testLAN" virtualbox связность ВМ testClient1 и testServer1 в VLAN 1 и связность ВМ testClient2 и testServer2 в VLAN 2

#### Конфигурируем интерфейсы на RHEL-based системах

Конфигурируем интерфейсы на RHEL-based системах testClient1 и testServer1 (IP-адреса 10.10.10.254/24 и 10.10.10.1/24 соответственно), проверяем связность:

```
[admin_insta11@mv334 lacp_lab]$ vagrant ssh testClient1
Last login: Sat Nov 28 15:49:46 2026 from 10.0.2.2
[vagrant@testClient1 ~]$ 
[vagrant@testClient1 ~]$ sudo -i
[root@testClient1 ~]# 
[root@testClient1 ~]# cat > /etc/sysconfig/network-scripts/ifcfg-vlan1
VLAN=yes
#Тип интерфейса - VLAN
TYPE=Vlan
#Указываем физическое устройство, через которые будет работать VLAN
PHYSDEV=eth1
#Указываем номер VLAN (VLAN_ID)
VLAN_ID=1
VLAN_NAME_TYPE=DEV_PLUS_VID_NO_PAD
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
#Указываем IP-адрес интерфейса
IPADDR=10.10.10.254
#Указываем префикс (маску) подсети
PREFIX=24
#Указываем имя vlan
NAME=vlan1
#Указываем имя подинтерфейса
DEVICE=eth1.1
ONBOOT=yes
[root@testClient1 ~]# 
[root@testClient1 ~]# systemctl restart NetworkManager
[root@testClient1 ~]# 
[root@testClient1 ~]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:d8:a1:08 brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute eth0
       valid_lft 86395sec preferred_lft 86395sec
    inet6 fd17:625c:f037:2:d15e:981b:5e64:6e9c/64 scope global dynamic noprefixroute 
       valid_lft 86395sec preferred_lft 14395sec
    inet6 fe80::6640:8ead:e817:629e/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:c5:03:25 brd ff:ff:ff:ff:ff:ff
    altname enp0s8
    inet6 fe80::16ca:78f5:c5c8:2bbb/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:97:d9:17 brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.21/24 brd 192.168.56.255 scope global noprefixroute eth2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe97:d917/64 scope link 
       valid_lft forever preferred_lft forever
5: eth1.1@eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 08:00:27:c5:03:25 brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.254/24 brd 10.10.10.255 scope global noprefixroute eth1.1
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fec5:325/64 scope link 
       valid_lft forever preferred_lft forever
[root@testClient1 ~]# 
[root@testClient1 ~]# exit
logout
[vagrant@testClient1 ~]$ 
[vagrant@testClient1 ~]$ exit
logout
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ vagrant ssh testServer1
Last login: Sat Nov 28 15:49:46 2026 from 10.0.2.2
[vagrant@testServer1 ~]$ 
[vagrant@testServer1 ~]$ sudo -i
[root@testServer1 ~]# 
[root@testServer1 ~]# cat > /etc/sysconfig/network-scripts/ifcfg-vlan1
VLAN=yes
#Тип интерфейса - VLAN
TYPE=Vlan
#Указываем физическое устройство, через которые будет работать VLAN
PHYSDEV=eth1
#Указываем номер VLAN (VLAN_ID)
VLAN_ID=1
VLAN_NAME_TYPE=DEV_PLUS_VID_NO_PAD
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
#Указываем IP-адрес интерфейса
IPADDR=10.10.10.1
#Указываем префикс (маску) подсети
PREFIX=24
#Указываем имя vlan
NAME=vlan1
#Указываем имя подинтерфейса
DEVICE=eth1.1
ONBOOT=yes
[root@testServer1 ~]# 
[root@testServer1 ~]# systemctl restart NetworkManager
[root@testServer1 ~]# 
[root@testServer1 ~]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:d8:a1:08 brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute eth0
       valid_lft 86396sec preferred_lft 86396sec
    inet6 fd17:625c:f037:2:850:aaac:973d:4744/64 scope global dynamic noprefixroute 
       valid_lft 86397sec preferred_lft 14397sec
    inet6 fe80::5bac:2543:8034:2ea2/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:ed:04:fd brd ff:ff:ff:ff:ff:ff
    altname enp0s8
    inet6 fe80::2982:4a85:9169:4fd8/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:7f:61:34 brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.22/24 brd 192.168.56.255 scope global noprefixroute eth2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe7f:6134/64 scope link 
       valid_lft forever preferred_lft forever
5: eth1.1@eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 08:00:27:ed:04:fd brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.1/24 brd 10.10.10.255 scope global noprefixroute eth1.1
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:feed:4fd/64 scope link 
       valid_lft forever preferred_lft forever
[root@testServer1 ~]# 
[root@testServer1 ~]# ping 10.10.10.254
PING 10.10.10.254 (10.10.10.254) 56(84) bytes of data.
64 bytes from 10.10.10.254: icmp_seq=1 ttl=64 time=1.75 ms
64 bytes from 10.10.10.254: icmp_seq=2 ttl=64 time=1.22 ms
64 bytes from 10.10.10.254: icmp_seq=3 ttl=64 time=1.24 ms
64 bytes from 10.10.10.254: icmp_seq=4 ttl=64 time=1.22 ms
64 bytes from 10.10.10.254: icmp_seq=5 ttl=64 time=1.23 ms
^C
--- 10.10.10.254 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4074ms
rtt min/avg/max/mdev = 1.216/1.330/1.749/0.209 ms
[root@testServer1 ~]# 
```

#### Конфигурируем интерфейсы на Ubuntu системах

Конфигурируем интерфейсы на Ubuntu системах testClient2 и testServer2 (IP-адреса 10.10.10.253/24 и 10.10.10.2/24 соответственно), проверяем связность:

```
admin_insta11@mv334 lacp_lab]$ vagrant ssh testClient2
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Nov 29 01:37:28 PM UTC 2026

  System load:           0.16
  Usage of /:            16.2% of 30.34GB
  Memory usage:          25%
  Swap usage:            0%
  Processes:             141
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Sat Nov 28 15:50:31 2026 from 10.0.2.2
vagrant@testClient2:~$ 
vagrant@testClient2:~$ sudo -i
root@testClient2:~# 
root@testClient2:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:16:dd:ef brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic eth0
       valid_lft 79579sec preferred_lft 79579sec
    inet6 fd17:625c:f037:2:a00:27ff:fe16:ddef/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 86256sec preferred_lft 14256sec
    inet6 fe80::a00:27ff:fe16:ddef/64 scope link 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 08:00:27:29:79:fa brd ff:ff:ff:ff:ff:ff
    altname enp0s8
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:aa:39:bf brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.31/24 brd 192.168.56.255 scope global eth2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:feaa:39bf/64 scope link 
       valid_lft forever preferred_lft forever
root@testClient2:~#
root@testClient2:~# cat > /etc/netplan/50-cloud-init.yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    ethernets:
        eth0:
            dhcp4: true
        #В разделе ethernets добавляем порт, на котором будем настраивать VLAN
        
        eth1:
    #Настройка VLAN
    vlans:
        #Имя VLANа
        vlan2:
          #Указываем номер VLAN`а
          id: 2
          #Имя физического интерфейса
          link: enp0s8
          #Отключение DHCP-клиента
          dhcp4: no
          #Указываем ip-адрес
          addresses: [10.10.10.25
root@testClient2:~# vi /etc/netplan/50-cloud-init.yaml
root@testClient2:~# 
root@testClient2:~# cat /etc/netplan/50-cloud-init.yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    ethernets:
        eth0:
            dhcp4: true
        #В разделе ethernets добавляем порт, на котором будем настраивать VLAN
        eth1: {}
    #Настройка VLAN
    vlans:
        #Имя VLANа
        vlan2:
          #Указываем номер VLAN`а
          id: 2
          #Имя физического интерфейса
          link: eth1
          #Отключение DHCP-клиента
          dhcp4: no
          #Указываем ip-адрес
          addresses: [10.10.10.253/24]
root@testClient2:~# 
root@testClient2:~# netplan apply
root@testClient2:~# 
root@testClient2:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:16:dd:ef brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic eth0
       valid_lft 86358sec preferred_lft 86358sec
    inet6 fd17:625c:f037:2:a00:27ff:fe16:ddef/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 86359sec preferred_lft 14359sec
    inet6 fe80::a00:27ff:fe16:ddef/64 scope link 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:29:79:fa brd ff:ff:ff:ff:ff:ff
    altname enp0s8
    inet6 fe80::a00:27ff:fe29:79fa/64 scope link 
       valid_lft forever preferred_lft forever
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:aa:39:bf brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.31/24 brd 192.168.56.255 scope global eth2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:feaa:39bf/64 scope link 
       valid_lft forever preferred_lft forever
5: vlan2@eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 08:00:27:29:79:fa brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.253/24 brd 10.10.10.255 scope global vlan2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe29:79fa/64 scope link 
       valid_lft forever preferred_lft forever
root@testClient2:~# 
root@testClient2:~# exit
vagrant@testClient2:~$ exit
logout
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ vagrant ssh testServer2
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Nov 29 01:51:30 PM UTC 2026

  System load:           0.08
  Usage of /:            16.2% of 30.34GB
  Memory usage:          26%
  Swap usage:            0%
  Processes:             143
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Sat Nov 28 15:50:31 2026 from 10.0.2.2
vagrant@testServer2:~$ 
vagrant@testServer2:~$ sudo -i
root@testServer2:~# 
root@testServer2:~# cat > /etc/netplan/50-cloud-init.yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    ethernets:
        eth0:
            dhcp4: true
        #В разделе ethernets добавляем порт, на котором будем настраивать VLAN
        eth1: {}
    #Настройка VLAN
    vlans:
        #Имя VLANа
        vlan2:
          #Указываем номер VLAN`а
          id: 2
          #Имя физического интерфейса
          link: eth1
          #Отключение DHCP-клиента
          dhcp4: no
          #Указываем ip-адрес
          addresses: [10.10.10.2/24]
root@testServer2:~# 
root@testServer2:~# netplan apply
root@testServer2:~# 
root@testServer2:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:16:dd:ef brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic eth0
       valid_lft 86386sec preferred_lft 86386sec
    inet6 fd17:625c:f037:2:a00:27ff:fe16:ddef/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 86392sec preferred_lft 14392sec
    inet6 fe80::a00:27ff:fe16:ddef/64 scope link 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:bd:12:25 brd ff:ff:ff:ff:ff:ff
    altname enp0s8
    inet6 fe80::a00:27ff:febd:1225/64 scope link 
       valid_lft forever preferred_lft forever
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:87:6e:df brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.32/24 brd 192.168.56.255 scope global eth2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe87:6edf/64 scope link 
       valid_lft forever preferred_lft forever
5: vlan2@eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 08:00:27:bd:12:25 brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.2/24 brd 10.10.10.255 scope global vlan2
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:febd:1225/64 scope link 
       valid_lft forever preferred_lft forever
root@testServer2:~# 
root@testServer2:~# ping 10.10.10.253
PING 10.10.10.253 (10.10.10.253) 56(84) bytes of data.
64 bytes from 10.10.10.253: icmp_seq=1 ttl=64 time=1.51 ms
64 bytes from 10.10.10.253: icmp_seq=2 ttl=64 time=0.743 ms
64 bytes from 10.10.10.253: icmp_seq=3 ttl=64 time=0.803 ms
64 bytes from 10.10.10.253: icmp_seq=4 ttl=64 time=0.761 ms
64 bytes from 10.10.10.253: icmp_seq=5 ttl=64 time=0.847 ms
64 bytes from 10.10.10.253: icmp_seq=6 ttl=64 time=0.809 ms
^C
--- 10.10.10.253 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5009ms
rtt min/avg/max/mdev = 0.743/0.911/1.506/0.267 ms
root@testServer2:~# 
root@testServer2:~# 
root@testServer2:~# ping 10.10.10.254
PING 10.10.10.254 (10.10.10.254) 56(84) bytes of data.
From 10.10.10.2 icmp_seq=1 Destination Host Unreachable
From 10.10.10.2 icmp_seq=2 Destination Host Unreachable
From 10.10.10.2 icmp_seq=3 Destination Host Unreachable
^C
--- 10.10.10.254 ping statistics ---
5 packets transmitted, 0 received, +3 errors, 100% packet loss, time 4104ms
pipe 4
root@testServer2:~# ping 10.10.10.1
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
From 10.10.10.2 icmp_seq=1 Destination Host Unreachable
From 10.10.10.2 icmp_seq=2 Destination Host Unreachable
From 10.10.10.2 icmp_seq=3 Destination Host Unreachable
^C
--- 10.10.10.1 ping statistics ---
4 packets transmitted, 0 received, +3 errors, 100% packet loss, time 3071ms
pipe 3
root@testServer2:~# 
```

В листингах выше видно, что с testServer2 (10.10.10.2) проходят пинги до testClient2 (IP-адреса 10.10.10.253), но при этом
не проходят до testServer1 (10.10.10.1) и до testClient1 (IP-адреса 10.10.10.254).
Аналогично, с testServer1 (10.10.1012) проходят пинги до testClient1 (IP-адреса 10.10.10.254), но при этом
не проходят до testServer2 (10.10.10.2) и до testClient2 (IP-адреса 10.10.10.253).

Эти результаты соответствуют топологии и конфигурации сети: 

- хотя все интерфейсы eth1 хостов testServer1 (10.10.10.1/24), testClient1 (10.10.10.254/24), testServer2 (10.10.10.2/24) и testClient2 (IP-адрес 10.10.10.253.24) находятся в одной сконфигурированной сети "testLAN" в virtualbox, и хотя все их адреса относятся у одной подсети 10.10.10.0.24, но при этом:
  
- testServer1 (IP-адрес 10.10.10.1) и testClient1 (IP-адрес 10.10.10.254) находятся в VLAN 1.

- testServer2 (IP-адрес 10.10.10.2) и testClient2 (IP-адрес 10.10.10.253) находятся в VLAN 2.


## 2. Конфигурируем статический bonding в режиме active-backup между inetRouter и centralRouter

Bond интерфейс будет работать через порты eth1 и eth2.

#### Конфигурируем интерфейсы bond0 (master) и физические интерфейсы eth1,eth2 (slave)  на inetRouter и centralRouter:

На inetRouter:

```
admin_insta11@mv334 lacp_lab]$ vagrant ssh inetRouter
Last login: Sat Nov 28 15:49:46 2026 from 10.0.2.2
[vagrant@inetRouter ~]$ 
[vagrant@inetRouter ~]$ sudo -i
[root@inetRouter ~]# 
[root@inetRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-eth1
[root@inetRouter ~]# 
[root@inetRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-eth2
[root@inetRouter ~]# 
[root@inetRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-bond0
[root@inetRouter ~]# 
[root@inetRouter ~]# 
[root@inetRouter ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth1
#Имя физического интерфейса
DEVICE=eth1
#Включать интерфейс при запуске системы
ONBOOT=yes
#Отключение DHCP-клиента
BOOTPROTO=none
#Указываем, что порт часть bond-интерфейса
MASTER=bond0
#Указываем роль bond
SLAVE=yes
NM_CONTROLLED=yes
USERCTL=no
[root@inetRouter ~]# 
[root@inetRouter ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth2
#Имя физического интерфейса
DEVICE=eth2
#Включать интерфейс при запуске системы
ONBOOT=yes
#Отключение DHCP-клиента
BOOTPROTO=none
#Указываем, что порт часть bond-интерфейса
MASTER=bond0
#Указываем роль bond
SLAVE=yes
NM_CONTROLLED=yes
USERCTL=no
[root@inetRouter ~]# 
[root@inetRouter ~]# cat /etc/sysconfig/network-scripts/ifcfg-bond0
DEVICE=bond0
NAME=bond0
#Тип интерфейса — bond
TYPE=Bond
BONDING_MASTER=yes
#Указаваем IP-адрес 
IPADDR=192.168.255.1
#Указываем маску подсети
NETMASK=255.255.255.252
ONBOOT=yes
BOOTPROTO=static
#Указываем режим работы bond-интерфейса Active-Backup
# fail_over_mac=1 — данная опция «разрешает отвалиться» одному интерфейсу
BONDING_OPTS="mode=1 miimon=100 fail_over_mac=1"
NM_CONTROLLED=yes
[root@inetRouter ~]# 
[root@inetRouter ~]# systemctl restart NetworkManager
[root@inetRouter ~]# 
[root@inetRouter ~]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:d8:a1:08 brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute eth0
       valid_lft 86395sec preferred_lft 86395sec
    inet6 fd17:625c:f037:2:c2e4:efb2:c36d:7dd1/64 scope global dynamic noprefixroute 
       valid_lft 86395sec preferred_lft 14395sec
    inet6 fe80::cdaf:3556:68bf:49f9/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc fq_codel master bond0 state UP group default qlen 1000
    link/ether 08:00:27:54:b5:d5 brd ff:ff:ff:ff:ff:ff
    altname enp0s8
4: eth2: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc fq_codel master bond0 state UP group default qlen 1000
    link/ether 08:00:27:78:e0:10 brd ff:ff:ff:ff:ff:ff
    altname enp0s9
5: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:bd:35:84 brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.10/24 brd 192.168.56.255 scope global noprefixroute eth3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:febd:3584/64 scope link 
       valid_lft forever preferred_lft forever
6: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 08:00:27:54:b5:d5 brd ff:ff:ff:ff:ff:ff
    inet 192.168.255.1/30 brd 192.168.255.3 scope global noprefixroute bond0
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe54:b5d5/64 scope link 
       valid_lft forever preferred_lft forever
[root@inetRouter ~]#
```

и аналогично на centralRouter:

```
[vagrant@centralRouter ~]$ sudo -i
[root@centralRouter ~]# 
[root@centralRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-eth1
[root@centralRouter ~]# 
[root@centralRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-eth2
[root@centralRouter ~]# 
[root@centralRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-bond0
[root@centralRouter ~]# 
[root@centralRouter ~]# 
[root@centralRouter ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth1
#Имя физического интерфейса
DEVICE=eth1
#Включать интерфейс при запуске системы
ONBOOT=yes
#Отключение DHCP-клиента
BOOTPROTO=none
#Указываем, что порт часть bond-интерфейса
MASTER=bond0
#Указываем роль bond
SLAVE=yes
NM_CONTROLLED=yes
USERCTL=no
[root@centralRouter ~]# 
[root@centralRouter ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth2
#Имя физического интерфейса
DEVICE=eth2
#Включать интерфейс при запуске системы
ONBOOT=yes
#Отключение DHCP-клиента
BOOTPROTO=none
#Указываем, что порт часть bond-интерфейса
MASTER=bond0
#Указываем роль bond
SLAVE=yes
NM_CONTROLLED=yes
USERCTL=no
[root@centralRouter ~]# 
[root@centralRouter ~]# cat /etc/sysconfig/network-scripts/ifcfg-bond0
DEVICE=bond0
NAME=bond0
#Тип интерфейса — bond
TYPE=Bond
BONDING_MASTER=yes
#Указаваем IP-адрес 
IPADDR=192.168.255.2
#Указываем маску подсети
NETMASK=255.255.255.252
ONBOOT=yes
BOOTPROTO=static
#Указываем режим работы bond-интерфейса Active-Backup
# fail_over_mac=1 — данная опция «разрешает отвалиться» одному интерфейсу
BONDING_OPTS="mode=1 miimon=100 fail_over_mac=1"
NM_CONTROLLED=yes
[root@centralRouter ~]# 
[root@centralRouter ~]# vim /etc/sysconfig/network-scripts/ifcfg-bond0
[root@centralRouter ~]# 
[root@centralRouter ~]# systemctl restart NetworkManager
[root@centralRouter ~]# 
[root@centralRouter ~]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:d8:a1:08 brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute eth0
       valid_lft 86396sec preferred_lft 86396sec
    inet6 fd17:625c:f037:2:3cd7:81cc:168a:8cdb/64 scope global dynamic noprefixroute 
       valid_lft 86396sec preferred_lft 14396sec
    inet6 fe80::b893:bed7:63c4:80c/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:b4:1a:a3 brd ff:ff:ff:ff:ff:ff
    altname enp0s8
    inet6 fe80::d503:301b:7d8:7359/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:b0:f2:84 brd ff:ff:ff:ff:ff:ff
    altname enp0s9
    inet6 fe80::cf5c:899f:efbf:808f/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
5: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:5b:8a:85 brd ff:ff:ff:ff:ff:ff
    altname enp0s17
    inet 192.168.255.9/30 brd 192.168.255.11 scope global noprefixroute eth3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe5b:8a85/64 scope link 
       valid_lft forever preferred_lft forever
6: eth4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:68:e9:f0 brd ff:ff:ff:ff:ff:ff
    altname enp0s19
    inet 192.168.56.11/24 brd 192.168.56.255 scope global noprefixroute eth4
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe68:e9f0/64 scope link 
       valid_lft forever preferred_lft forever
7: bond0: <NO-CARRIER,BROADCAST,MULTICAST,MASTER,UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether fa:c2:ac:42:3a:ea brd ff:ff:ff:ff:ff:ff
    inet 192.168.255.2/30 brd 192.168.255.3 scope global noprefixroute bond0
       valid_lft forever preferred_lft forever
[root@centralRouter ~]# 
```

### Проверяем прохождение трафика через созданный интерфейс bond0 и через физические интерфейсы eth1,eth2

Запускаем бесконечный пинг с centralRouter на inetRouter:

```
[root@centralRouter ~]# ping 192.168.255.1
PING 192.168.255.1 (192.168.255.1) 56(84) bytes of data.
64 bytes from 192.168.255.1: icmp_seq=1 ttl=64 time=1.05 ms
64 bytes from 192.168.255.1: icmp_seq=2 ttl=64 time=1.23 ms
64 bytes from 192.168.255.1: icmp_seq=3 ttl=64 time=1.25 ms
64 bytes from 192.168.255.1: icmp_seq=4 ttl=64 time=1.10 ms
64 bytes from 192.168.255.1: icmp_seq=5 ttl=64 time=1.20 ms
64 bytes from 192.168.255.1: icmp_seq=6 ttl=64 time=1.24 ms
<...>
```

В это время на inetRouter смотрим статус интерфейса bond0 и прохождение трафика с помощью tcpdump:

1. Трафик ICMP идёт через общий bond0 интерфейс и через физический интерфейс eth1 - активным интерфейсом
является физический интерфейс eth1:

```
[root@inetRouter ~]# tcpdump -ni bond0
dropped privs to tcpdump
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on bond0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:19:57.316083 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 75, length 64
15:19:57.316124 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 75, length 64
15:19:58.334292 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 76, length 64
15:19:58.334356 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 76, length 64
15:19:59.335725 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 77, length 64
15:19:59.335825 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 77, length 64
15:20:00.336401 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 78, length 64
15:20:00.336505 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 78, length 64
^C
8 packets captured
8 packets received by filter
0 packets dropped by kernel
[root@inetRouter ~]#
[root@inetRouter ~]# tcpdump -ni eth1 
dropped privs to tcpdump
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth1, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:19:11.247590 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 29, length 64
15:19:11.247654 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 29, length 64
15:19:12.249053 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 30, length 64
15:19:12.249163 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 30, length 64
15:19:13.250368 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 31, length 64
15:19:13.250434 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 31, length 64
15:19:14.251885 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 32, length 64
15:19:14.251989 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 32, length 64
15:19:15.253250 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 33, length 64
15:19:15.253346 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 33, length 64
15:19:16.254751 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 34, length 64
15:19:16.254842 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 34, length 64
^C
12 packets captured
12 packets received by filter
0 packets dropped by kernel
[root@inetRouter ~]# tcpdump -ni eth2
dropped privs to tcpdump
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth2, link-type EN10MB (Ethernet), snapshot length 262144 bytes
^C
0 packets captured
0 packets received by filter
0 packets dropped by kernel
[root@inetRouter ~]#
[root@inetRouter ~]# cat /proc/net/bonding/bond0
Ethernet Channel Bonding Driver: v5.14.0-687.39.1.el9_8.x86_64

Bonding Mode: fault-tolerance (active-backup) (fail_over_mac active)
Primary Slave: None
Currently Active Slave: eth1
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0
Peer Notification Delay (ms): 0

Slave Interface: eth1
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 1
Permanent HW addr: 08:00:27:54:b5:d5
Slave queue ID: 0

Slave Interface: eth2
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 08:00:27:78:e0:10
Slave queue ID: 0
[root@inetRouter ~]# 
```

2. Для проверки выключаем интерфейс eth1 и проверяем прохождение трафика .
Теперь трафик ICMP идёт через общий bond0 интерфейс и через физический интерфейс eth2 - активным интерфейсом
является физический интерфейс eth2.
Включаем интерфейс eth1 обратно - но при этом прохождение трафика сохраняется через интерфейс eth2, он остаётся
активным, несмотря на включение интерфейса eth1.


```
[root@inetRouter ~]# 
[root@inetRouter ~]# ip link set dev eth1 down
[root@inetRouter ~]# 
[root@inetRouter ~]# 
[root@inetRouter ~]# tcpdump -ni bond0
dropped privs to tcpdump
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on bond0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:20:42.453633 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 120, length 64
15:20:42.453742 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 120, length 64
15:20:43.454554 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 121, length 64
15:20:43.454664 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 121, length 64
15:20:44.456081 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 122, length 64
15:20:44.456141 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 122, length 64
^C
6 packets captured
6 packets received by filter
0 packets dropped by kernel
[root@inetRouter ~]# 
[root@inetRouter ~]# tcpdump -ni eth1 
tcpdump: eth1: That device is not up
[root@inetRouter ~]# 
[root@inetRouter ~]# tcpdump -ni eth2
dropped privs to tcpdump
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth2, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:21:00.488538 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 138, length 64
15:21:00.488602 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 138, length 64
15:21:01.489547 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 139, length 64
15:21:01.489611 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 139, length 64
15:21:02.490844 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 140, length 64
15:21:02.490910 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 140, length 64
15:21:03.492389 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 141, length 64
15:21:03.492496 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 141, length 64
15:21:04.493896 IP 192.168.255.2 > 192.168.255.1: ICMP echo request, id 3, seq 142, length 64
15:21:04.494042 IP 192.168.255.1 > 192.168.255.2: ICMP echo reply, id 3, seq 142, length 64
^C
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[root@inetRouter ~]# 
[root@inetRouter ~]# ip link set dev eth1 up
[root@inetRouter ~]# 
[root@inetRouter ~]# cat /proc/net/bonding/bond0
Ethernet Channel Bonding Driver: v5.14.0-687.39.1.el9_8.x86_64

Bonding Mode: fault-tolerance (active-backup) (fail_over_mac active)
Primary Slave: None
Currently Active Slave: eth2
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0
Peer Notification Delay (ms): 0

Slave Interface: eth1
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 1
Permanent HW addr: 08:00:27:54:b5:d5
Slave queue ID: 0

Slave Interface: eth2
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 08:00:27:78:e0:10
Slave queue ID: 0
[root@inetRouter ~]# 
```

### Провизионинг сделанных конфигураций средствами ansible

Все сделанные выше конфигурации можно реализовать средствами ansible

Общий вид проекта:

```
[admin_insta11@mv334 lacp_lab]$ tree
.
├── ansible
│   ├── hosts
│   ├── provision.yml
│   └── templates
│       ├── 50-cloud-init.yaml.j2
│       ├── ifcfg-bond0.j2
│       └── ifcfg-vlan1.j2
└── Vagrantfile

2 directories, 6 files
```

Ниже приведён ansible playbook, inventory и необходимые шаблоны:

```
[admin_insta11@mv334 lacp_lab]$ cat ansible/hosts 
[vagrant_boxes]

inetRouter ansible_host=127.0.0.1 ansible_port=2222 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/inetRouter/virtualbox/private_key bond_ip=192.168.255.1
office1Router ansible_host=127.0.0.1 ansible_port=2201 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/office1Router/virtualbox/private_key bond_ip=192.168.255.2
testClient1 ansible_host=127.0.0.1 ansible_port=2202 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/testClient1/virtualbox/private_key vlan_id=1 vlan_ip=10.10.10.254
testClient2 ansible_host=127.0.0.1 ansible_port=2204 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/testClient2/virtualbox/private_key vlan_id=2 vlan_ip=10.10.10.253
testServer1 ansible_host=127.0.0.1 ansible_port=2203 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/testServer1/virtualbox/private_key vlan_id=1 vlan_ip=10.10.10.1
testServer2 ansible_host=127.0.0.1 ansible_port=2205 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/testServer2/virtualbox/private_key vlan_id=2 vlan_ip=10.10.10.2
centralRouter ansible_host=127.0.0.1 ansible_port=2200 ansible_private_key_file=/home/admin_insta11/lacp_lab/.vagrant/machines/centralRouter/virtualbox/private_key

[vagrant_boxes:vars]
ansible_user=vagrant
ansible_python_interpreter=/usr/bin/python3
host_key_checking=False
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ cat ansible/provision.yml 
- name: Base set up
  #Настройка производится на всех хостах
  hosts: all
  become: yes
  tasks:
  #Установка приложений на RedHat-based системах
  - name: install software on CentOS
    yum:
      name:
        - vim
        - traceroute
        - tcpdump
        - net-tools
      state: present
      update_cache: true
    when: (ansible_os_family == "RedHat")
  
  #Установка приложений на Debian-based системах
  - name: install software on Debian-based
    apt:
      name: 
        - vim
        - traceroute
        - tcpdump
        - net-tools
      state: present
      update_cache: true
    when: (ansible_os_family == "Debian")

- name: set up vlan1 (RHEL-based hosts)
  #Настройка будет производиться на хостах testClient1 и testServer1
  hosts: testClient1,testServer1
  #Настройка производится от root-пользователя
  become: yes
  tasks:
  #Добавление темплейта в файл /etc/sysconfig/network-scripts/ifcfg-vlan1
  - name: set up vlan1
    template:
      src: ifcfg-vlan1.j2
      dest: /etc/sysconfig/network-scripts/ifcfg-vlan1
      owner: root
      group: root
      mode: 0644
  
  #Перезапуск службы NetworkManager
  - name: restart network for vlan1
    service:
      name: NetworkManager
      state: restarted

- name: set up vlan2 (Ubuntu hosts)
  hosts: testClient2,testServer2
  become: yes
  tasks:
  - name: set up vlan2
    template:
      src: 50-cloud-init.yaml.j2
      dest: /etc/netplan/50-cloud-init.yaml 
      owner: root
      group: root
      mode: 0644

  - name: apply set up vlan2
    shell: netplan apply
    become: true

- name: set up bond0
  hosts: inetRouter,centralRouter
  become: yes
  tasks:
  - name: set up ifcfg-bond0
    template:
      src: ifcfg-bond0.j2
      dest: /etc/sysconfig/network-scripts/ifcfg-bond0
      owner: root
      group: root
      mode: 0644
  
  - name: set up eth1,eth2
    copy: 
      src: "{{ item }}" 
      dest: /etc/sysconfig/network-scripts/
      owner: root
      group: root
      mode: 0644
    with_items:
      - templates/ifcfg-eth1
      - templates/ifcfg-eth2
  #Перезагрузка хостов 
  - name: restart hosts for bond0
    reboot:
      reboot_timeout: 3600

[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ cat ansible/templates/50-cloud-init.yaml.j2 
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    ethernets:
        enp0s3:
            dhcp4: true
     
        enp0s8: {}
    
    vlans:
        vlan{{ vlan_id }}:
          id: {{ vlan_id }}
          link: enp0s8
          dhcp4: no
          addresses: [{{ vlan_ip }}/24]
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ cat ansible/templates/ifcfg-bond0.j2 
DEVICE=bond0
NAME=bond0
TYPE=Bond
BONDING_MASTER=yes
IPADDR={{ bond_ip }}
NETMASK=255.255.255.252
ONBOOT=yes
BOOTPROTO=static
BONDING_OPTS="mode=1 miimon=100 fail_over_mac=1"
NM_CONTROLLED=yes
USERCTL=no
[admin_insta11@mv334 lacp_lab]$ 
[admin_insta11@mv334 lacp_lab]$ cat ansible/templates/ifcfg-vlan1.j2 
VLAN=yes
TYPE=Vlan
PHYSDEV=eth1
VLAN_ID={{ vlan_id }}
VLAN_NAME_TYPE=DEV_PLUS_VID_NO_PAD
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
IPADDR={{ vlan_ip }}
PREFIX=24
NAME=vlan{{ vlan_id }}
DEVICE=eth1.{{ vlan_id }}
ONBOOT=yes
```

Репозиторий для развёртывания и конфигурирования лабораторного стенда средствами vagrant + ansible выложен по ссылке:  https://github.com/kosogoroff/lacp_lab.git
