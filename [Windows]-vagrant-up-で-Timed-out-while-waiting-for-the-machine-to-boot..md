vagrant upでタイムアウトエラーが出る場合の対処法

```
vagrant up
Bringing machine 'develop' up with 'virtualbox' provider...
==> develop: Cloning VM...
==> develop: Matching MAC address for NAT networking...
==> develop: Checking if box 'centos/7' is up to date...
==> develop: Setting the name of the VM: chef-repo_develop_1478105580981_46375
==> develop: Clearing any previously set network interfaces...
==> develop: Preparing network interfaces based on configuration...
    develop: Adapter 1: nat
    develop: Adapter 2: hostonly
==> develop: Forwarding ports...
    develop: 22 (guest) => 2222 (host) (adapter 1)
==> develop: Running 'pre-boot' VM customizations...
==> develop: Booting VM...
==> develop: Waiting for machine to boot. This may take a few minutes...
    develop: SSH address: 127.0.0.1:2222
    develop: SSH username: vagrant
    develop: SSH auth method: private key
Timed out while waiting for the machine to boot. This means that
Vagrant was unable to communicate with the guest machine within
the configured ("config.vm.boot_timeout" value) time period.

If you look above, you should be able to see the error(s) that
Vagrant had when attempting to connect to the machine. These errors
are usually good hints as to what may be wrong.

If you're using a custom box, make sure that networking is properly
working and you're able to connect to the machine. It is a common
problem that networking isn't setup properly in these boxes.
Verify that authentication configurations are also setup properly,
as well.

If the box appears to be booting properly, you may want to increase
the timeout ("config.vm.boot_timeout") value.
```

1. puttygen.exeを起動
2. 読込から`C:\Users\yuki\.vagrant.d\insecure_private_key`を読み込む
3. 秘密鍵の保存を押下
4. 鍵を守るためのパスフレーズなしで本当に保存するのですか？ はいを選択
5. `C:\Users\yuki\.vagrant.d\insecure_private_key.ppk`と保存する


https://git-for-windows.github.io/