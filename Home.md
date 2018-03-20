
## Git

### RSAKeyの登録

```
$ cd ~/.ssh
# 全部Enterで大丈夫
$ ssh-keygen -t rsa
# 公開鍵のコピー
$ pbcopy < ~/.ssh/id_rsa.pub
# SSHKeyを登録
https://github.com/settings/keys
```

### Pushまで

```
# Add
$ git add .
# Commit
$ git commit -m "message"
# Push
$ git push origin master 
```

### 最新にする

```
# Update
$ git pull
```
### リポジトリー確認

```
$ git remote -v
```