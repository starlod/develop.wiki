## install tools(Host)

- VirtualBox https://www.virtualbox.org/
- Vagrant https://www.vagrantup.com/
- Chef Development Kit https://downloads.chef.io/chef-dk/

```
VBoxManage -v
5.1.8r111374

vagrant -v
Vagrant 1.8.6

chef -v
  Chef Development Kit Version: 0.19.6
  chef-client version: 12.15.19
  delivery version: master (802e801d920ea6b6d48db735aa7c6e7a6194bea4)
  berks version: 5.1.0
  kitchen version: 1.13.2

chef exec ruby -v
  ruby 2.3.1p112 (2016-04-26 revision 54768) [x86_64-darwin13]
```

Windowsの場合は下記のコマンドでVirtualBoxのバージョン確認ができます。

```
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" -v
5.1.8r111374
```

## install plugins(Host)

```
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-hostsupdater
vagrant plugin list

chef gem install knife-solo
chef gem list | grep -e knife-solo -e berkshelf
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

- インストール時は最新の状態なはずなので、アップデートは不要です。
- ツール自体のアップデートは再度インストーラを落としてきてインストールする。

# destroy(Host)

```
vagrant destroy -f
```

## その他

`vagrant-hostsupdater`プラグインを導入することで`vagrant up`及び`vagrant halt`時に自動的に`/etc/hosts`を書き込んでくれるが、所有者がrootになっているため毎回パスワードを求められる。それが面倒な場合は所有者を実行ユーザーに変えておくと良いだろう。

```
sudo chown hoge-user /etc/hosts
```