## Chefリポジトリを作成する

```
* chef repository init
chef exec knife solo init chef-repo
```

## Cookbookを作成する

```
* cookbook book create
chef exec knife cookbook create cookbook_name -o site-cookbooks
```

## Chefを適用する

```
* server name setting
vagrant ssh-config --host server_name >> ~/.ssh/config
* chef-prepare
chef exec knife solo prepare server_name
```

## Chefを実行する

```
* chef-run(1)
chef exec knife solo cook server_name
* chef-run(2)
chef exec knife solo cook server_name nodes/vagrant.json
* chef-run(3) Multiple Servers
echo node1 node2 node3 | xargs -n 1 knife solo cook
* chef-run(4)
chef exec knife solo cook dev -o "develop::default"}
* chef-clean
chef exec knife solo clean server_name
```