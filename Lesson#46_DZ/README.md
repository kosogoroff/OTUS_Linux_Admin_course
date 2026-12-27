 # Занятие 21.12.2026 "46 - Postgres: Backup + Репликация"

Репликация postgres

## Цель:

Научиться настраивать репликацию и создавать резервные копии в СУБД PostgreSQL;

## Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


## Что нужно сделать?

    настроить hot_standby репликацию с использованием слотов
    настроить правильное резервное копирование

# Решение

### 1. Создание ВМ

Ниже приведён Vagrantfile для создания ВМ:

```
admin_insta11@mv334 postgresql_lab]$ cat Vagrantfile
# Описание параметров ВМ
BOX_NAME = ENV['VAGRANT_BOX'] || 'ubuntu/jammy64'

MACHINES = {
  # Имя DV "pam"
  :node1 => {
        # VM box
        :box_name => BOX_NAME,
        # Имя VM
        :vm_name => "node1",
        # Количество ядер CPU
        :cpus => 2,
        # Указываем количество ОЗУ (В Мегабайтах)
        :memory => 2048,
        # Указываем IP-адрес для ВМ
        :ip => "192.168.57.11",
  },
  :node2 => {
        :box_name => BOX_NAME,
        :vm_name => "node2",
        :cpus => 2,
        :memory => 2048,
        :ip => "192.168.57.12",

  },
  :barman => {
        :box_name => BOX_NAME,
        :vm_name => "barman",
        :cpus => 1,
        :memory => 2048,
        :ip => "192.168.57.13",

  },

}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|
    
    config.vm.define boxname do |box|
   
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]
      box.vm.network "private_network", ip: boxconfig[:ip]
      box.vm.provider "virtualbox" do |v|
        v.memory = boxconfig[:memory]
        v.cpus = boxconfig[:cpus]
      end

      # Запуск ansible-playbook
      if boxconfig[:vm_name] == "barman"
       box.vm.provision "ansible" do |ansible|
        ansible.playbook = "ansible/provision.yml"
        ansible.inventory_path = "ansible/hosts"
        ansible.host_key_checking = "false"
        ansible.limit = "all"
       end
      end
    end
  end
end
```

После запуска vagrant ВМ создаются:

```
admin_insta11@mv334 postgresql_lab]$ VAGRANT_BOX=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'node1' up with 'virtualbox' provider...
Bringing machine 'node2' up with 'virtualbox' provider...
Bringing machine 'barman' up with 'virtualbox' provider...
==> node1: Importing base box 'ubuntu-22.04-virtualbox'...
==> node1: Matching MAC address for NAT networking...
==> node1: Setting the name of the VM: postgresql_lab_node1_1798362537252_57334
==> node1: Clearing any previously set network interfaces...
==> node1: Preparing network interfaces based on configuration...
    node1: Adapter 1: nat
    node1: Adapter 2: hostonly
==> node1: Forwarding ports...
    node1: 22 (guest) => 2222 (host) (adapter 1)
==> node1: Running 'pre-boot' VM customizations...
==> node1: Booting VM...
==> node1: Waiting for machine to boot. This may take a few minutes...
    node1: SSH address: 127.0.0.1:2222
    node1: SSH username: vagrant
    node1: SSH auth method: private key
    node1: 
    node1: Vagrant insecure key detected. Vagrant will automatically replace
    node1: this with a newly generated keypair for better security.
    node1: 
    node1: Inserting generated public key within guest...
    node1: Removing insecure key from the guest if it's present...
    node1: Key inserted! Disconnecting and reconnecting using new SSH key...
==> node1: Machine booted and ready!
==> node1: Checking for guest additions in VM...
    node1: The guest additions on this VM do not match the installed version of
    node1: VirtualBox! In most cases this is fine, but in rare cases it can
    node1: prevent things such as shared folders from working properly. If you see
    node1: shared folder errors, please make sure the guest additions within the
    node1: virtual machine match the version of VirtualBox you have installed on
    node1: your host and reload your VM.
    node1: 
    node1: Guest Additions Version: 7.2.4
    node1: VirtualBox Version: 7.1
==> node1: Setting hostname...
==> node1: Configuring and enabling network interfaces...
==> node1: Mounting shared folders...
    node1: /home/admin_insta11/postgresql_lab => /vagrant
==> node2: Importing base box 'ubuntu-22.04-virtualbox'...
==> node2: Matching MAC address for NAT networking...
==> node2: Setting the name of the VM: postgresql_lab_node2_1798362631147_33284
==> node2: Fixed port collision for 22 => 2222. Now on port 2200.
==> node2: Clearing any previously set network interfaces...
==> node2: Preparing network interfaces based on configuration...
    node2: Adapter 1: nat
    node2: Adapter 2: hostonly
==> node2: Forwarding ports...
    node2: 22 (guest) => 2200 (host) (adapter 1)
==> node2: Running 'pre-boot' VM customizations...
==> node2: Booting VM...
==> node2: Waiting for machine to boot. This may take a few minutes...
    node2: SSH address: 127.0.0.1:2200
    node2: SSH username: vagrant
    node2: SSH auth method: private key
    node2: 
    node2: Vagrant insecure key detected. Vagrant will automatically replace
    node2: this with a newly generated keypair for better security.
    node2: 
    node2: Inserting generated public key within guest...
    node2: Removing insecure key from the guest if it's present...
    node2: Key inserted! Disconnecting and reconnecting using new SSH key...
==> node2: Machine booted and ready!
==> node2: Checking for guest additions in VM...
    node2: The guest additions on this VM do not match the installed version of
    node2: VirtualBox! In most cases this is fine, but in rare cases it can
    node2: prevent things such as shared folders from working properly. If you see
    node2: shared folder errors, please make sure the guest additions within the
    node2: virtual machine match the version of VirtualBox you have installed on
    node2: your host and reload your VM.
    node2: 
    node2: Guest Additions Version: 7.2.4
    node2: VirtualBox Version: 7.1
==> node2: Setting hostname...
==> node2: Configuring and enabling network interfaces...
==> node2: Mounting shared folders...
    node2: /home/admin_insta11/postgresql_lab => /vagrant
==> barman: Importing base box 'ubuntu-22.04-virtualbox'...
==> barman: Matching MAC address for NAT networking...
==> barman: Setting the name of the VM: postgresql_lab_barman_1798362724014_28329
==> barman: Fixed port collision for 22 => 2222. Now on port 2201.
==> barman: Clearing any previously set network interfaces...
==> barman: Preparing network interfaces based on configuration...
    barman: Adapter 1: nat
    barman: Adapter 2: hostonly
==> barman: Forwarding ports...
    barman: 22 (guest) => 2201 (host) (adapter 1)
==> barman: Running 'pre-boot' VM customizations...
==> barman: Booting VM...
==> barman: Waiting for machine to boot. This may take a few minutes...
    barman: SSH address: 127.0.0.1:2201
    barman: SSH username: vagrant
    barman: SSH auth method: private key
    barman: Warning: Connection reset. Retrying...
    barman: Warning: Remote connection disconnect. Retrying...
    barman: 
    barman: Vagrant insecure key detected. Vagrant will automatically replace
    barman: this with a newly generated keypair for better security.
    barman: 
    barman: Inserting generated public key within guest...
    barman: Removing insecure key from the guest if it's present...
    barman: Key inserted! Disconnecting and reconnecting using new SSH key...
==> barman: Machine booted and ready!
==> barman: Checking for guest additions in VM...
    barman: The guest additions on this VM do not match the installed version of
    barman: VirtualBox! In most cases this is fine, but in rare cases it can
    barman: prevent things such as shared folders from working properly. If you see
    barman: shared folder errors, please make sure the guest additions within the
    barman: virtual machine match the version of VirtualBox you have installed on
    barman: your host and reload your VM.
    barman: 
    barman: Guest Additions Version: 7.2.4
    barman: VirtualBox Version: 7.1
==> barman: Setting hostname...
==> barman: Configuring and enabling network interfaces...
==> barman: Mounting shared folders...
    barman: /home/admin_insta11/postgresql_lab => /vagrant
==> barman: Running provisioner: ansible...
`playbook` does not exist on the host: /home/admin_insta11/postgresql_lab/ansible/provision.yml
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ vagrant status
Current machine states:

node1                     running (virtualbox)
node2                     running (virtualbox)
barman                    running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
[admin_insta11@mv334 postgresql_lab]$
```

### 2. Конфигурирование Node1 , PostgreSQL master server

```
[admin_insta11@mv334 postgresql_lab]$ vagrant ssh node1
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec 27 09:16:04 AM UTC 2026

  System load:           0.0
  Usage of /:            15.4% of 30.34GB
  Memory usage:          11%
  Swap usage:            0%
  Processes:             141
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@node1:~$ 
vagrant@node1:~$ sudo -i
root@node1:~# 
root@node1:~# apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [4,136 kB]
Get:6 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3,855 kB]
Get:7 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [537 kB]
<...>

```
