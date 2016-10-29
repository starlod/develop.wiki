## vagrant(Host)

```
* boxの追加
vagrant box add NAME URL
* boxの確認
vagrant box list
* boxの削除
vagrant box remove NAME PROVIDER
* boxのpackage化
vagrant box repackage NAME PROVIDER
* 初期化(Atlas)
vagrant init centos/7
* 起動
vagrant up
* 状態確認
vagrant status
* 停止
vagrant halt
* 破棄
vagrant destroy
* 仮想マシンにログイン
vagrant ssh
* 仮想マシンの接続情報を表示
vagrant ssh-config
* プロビジョニングのみ再度実行します。（起動中のみ）
vagrant provision
```

## 参照

- Atlas https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1