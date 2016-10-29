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

### vagrant ssh-config

```
vagrant ssh-config --host [host-name] >> ~/.ssh/config
ssh [host-name]
```

### vagrant snapshot

単一スナップショット

```
* スナップショット作成
vagrant snapshot push
* スナップショット復元
vagrant snapshot pop
```

複数(名前付き)スナップショット

```
* スナップショット作成
vagrant snapshot save <スナップショット名>
* スナップショット復元
vagrant snapshot restore <スナップショット名>
* 名前付きスナップショットの一覧
vagrant snapshot list
```
## 参照

- Atlas https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1