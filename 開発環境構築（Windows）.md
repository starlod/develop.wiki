## install tools(Host)

- VirtualBox https://www.virtualbox.org/
- Vagrant https://www.vagrantup.com/
- Chef Development Kit https://downloads.chef.io/chef-dk/

```
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" -v
5.1.8r111374

vagrant -v
Vagrant 1.8.6

chef -v
Chef Development Kit Version: 0.18.30
chef-client version: 12.14.89
delivery version: master (d86679335580be3de22996ef294b20d525889d8d)
berks version: 5.1.0
kitchen version: 1.13.2

chef exec ruby -v
ruby 2.3.1p112 (2016-04-26 revision 54768) [x86_64-darwin13]
```

## install plugins(Host)

```
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-hostsupdater
vagrant plugin list
  vagrant-hostsupdater (1.0.2)
  vagrant-share (1.1.5, system)
  vagrant-vbguest (0.13.0)

chef gem install knife-solo
chef gem list | findstr "knife-solo berkshelf"
  berkshelf (5.1.0)
  berkshelf-api-client (3.0.0)
  knife-solo (0.6.0)
```

# update(Host)

```
vagrant box update
vagrant plugin update
sudo chef gem update --no-document --system
sudo chef gem update --no-document
```

# destroy(Host)

```
vagrant destroy -f
```