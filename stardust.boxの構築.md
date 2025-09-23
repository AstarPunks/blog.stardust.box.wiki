# EC2インスタンスの作成

 * DebianではなくKaliでの構築も考えたが、kaliはcursorのSSHリモートプラグインとの相性が悪いため、debianを選定した。

<img width="557" height="524" alt="image" src="https://github.com/user-attachments/assets/49a9f992-ef93-44db-95ca-6ceec424ad2e" />

# Debianの初期設定

## ホスト名をstardust.boxに変更する

```
admin@ip-172-31-44-226:~$ cat /etc/hostname 
stardust.box
```

## Adminユーザをstardustユーザに変更する

```
root@stardust:~# apt-get install rsync perl
root@stardust:~# id -nG admin
admin adm dialout cdrom floppy sudo audio dip video plugdev
root@stardust:~# adduser stardust
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for stardust
Enter the new value, or press ENTER for the default
        Full Name []: Stardust
        Room Number []: 
        Work Phone []: 
        Home Phone []: 
        Other []: 
Is the information correct? [Y/n] y
root@stardust:~# for g in $(id -nG admin); do usermod -aG "$g" stardust; done
root@stardust:~# rsync -aH /home/admin/ /home/stardust/
root@stardust:~# chown -R stardust:stardust /home/stardust
root@stardust:~# deluser --remove-home admin
```

# stardust.boxとgithub.comの連携をする

```
stardust✨stardust:~$ ssh-keygen -t ed25519 -f ~/.ssh/git@stardust.box.key -C "git@stardust.box"
stardust✨stardust:~$ cat <<'EOF' >> ~/.ssh/config
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/git@stardust.box.key
  IdentitiesOnly yes
EOF
stardust✨stardust:~$ chmod 600 ~/.ssh/config
stardust✨stardust:~$ ssh -T github.com
Hi AstarPunks! You've successfully authenticated, but GitHub does not provide shell access.
```



# Hugoでブログを構築する

## 必要なパッケージのインストール

```
stardust✨stardust:~$ sudo apt install -y nginx git curl
stardust✨stardust:~$ wget https://github.com/gohugoio/hugo/releases/download/v0.150.0/hugo_0.150.0_linux-amd64.deb
stardust✨stardust:~$ sudo apt install ./hugo_0.150.0_linux-amd64.deb 
stardust✨stardust:~$ hugo version
hugo v0.150.0-3f5473b7d4e7377e807290c3acc89feeef1aaa71 linux/amd64 BuildDate=2025-09-08T13:01:12Z VendorInfo=gohugoio
```

## ブログ公開用ディレクトリを作成する

```
stardust✨stardust:~$ sudo mkdir -p /var/www/blog
stardust✨stardust:~$ echo $USER
stardust
stardust✨stardust:~$ sudo chown -R $USER:$USER /var/www/blog
stardust✨stardust:~$ cd /var/www/blog
stardust✨stardust:/var/www/blog$ git clone git@github.com:AstarPunks/blog.stardust.box.git src
Cloning into 'src'...
warning: You appear to have cloned an empty repository.
stardust✨stardust:/var/www/blog$ cd src/
```

## blog.stardust.boxへの最初のコミット

```
stardust✨stardust:/var/www/blog/src$ echo "# blog.stardust.box" >> README.md
stardust✨stardust:/var/www/blog/src$ git config --global user.name "Stardust"
stardust✨stardust:/var/www/blog/src$ git config --global user.email "AstarPunks.Web3@gmail.com"
stardust✨stardust:/var/www/blog/src$ git add README.md
stardust✨stardust:/var/www/blog/src$ git commit -m "first commit"
stardust✨stardust:/var/www/blog/src$ git push
```

## hugoのconfig.tomlを作成する

```
stardust✨stardust:/var/www/blog/src$ cat > /var/www/blog/src/config.toml <<'EOF'
baseURL = "https://blog.stardust.box/"
languageCode = "ja"
title = "My Blog"
theme = "LoveIt"

[pagination]
  pagerSize = 10

[markup]
  [markup.tableOfContents]
    startLevel = 2
    endLevel   = 4
    ordered    = false

[params]
  [params.page.toc]
    enable     = true
    keepStatic = true
    auto       = true
EOF
```

## Hugoのテーマをインストールする

```
stardust✨stardust:/var/www/blog/src$ git submodule add https://github.com/dillonzq/LoveIt.git themes/LoveIt
stardust✨stardust:/var/www/blog/src$ git submodule update --init --recursive
stardust✨stardust:/var/www/blog/src$ git -C themes/LoveIt fetch --tags
stardust✨stardust:/var/www/blog/src$ git -C themes/LoveIt checkout v0.3.0
```

## Hugoをデプロイする

```
stardust✨stardust:/var/www/blog/src$ /usr/local/bin/hugo --minify -d /var/www/blog/public
```

## Nginxの設定を行う

```
stardust✨stardust:~$ sudo systemctl start nginx
stardust✨stardust:~$ sudo systemctl enable nginx
stardust✨stardust:~$ sudo tee /etc/nginx/sites-available/blog.conf >/dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name blog.stardust.box;

    root /var/www/blog/public;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
    location ~* \.(css|js|png|jpg|jpeg|gif|svg|webp|ico)$ {
        access_log off;
        add_header Cache-Control "public, max-age=31536000, immutable";
        try_files $uri =404;
    }
}
stardust✨stardust:~$ sudo ln -sf /etc/nginx/sites-available/blog.conf /etc/nginx/sites-enabled/blog.conf
stardust✨stardust:~$ sudo nginx -t && sudo systemctl reload nginx
```

## Lets Encryptを使用してHTTPS化する

```
stardust✨stardust:~$ sudo apt install -y certbot python3-certbot-nginx
stardust✨stardust:~$ sudo certbot --nginx -d blog.stardust.box
```

## Hugoで最初の投稿を作成する

```
stardust✨stardust:/var/www/blog/src$ mkdir -p content/posts
stardust✨stardust:/var/www/blog/src$ mkdir -p archetypes
stardust✨stardust:/var/www/blog/src$ tee archetypes/posts.md >/dev/null <<'EOF'
---
title: "{{ replace .Name "-" " " | title }}"
date: {{ .Date }}
draft: true
tags: []
categories: []
description: ""
---
EOF
stardust✨stardust:/var/www/blog/src$ hugo new posts/20250923/Hello-World.md
Content "/var/www/blog/src/content/posts/20250923/Hello-World.md" created
```

# Anyenvのインストール

```
stardust✨stardust:~$ git clone https://github.com/anyenv/anyenv ~/.anyenv
stardust✨stardust:~$ echo 'export PATH="$HOME/.anyenv/bin:$PATH"' >> ~/.bashrc
stardust✨stardust:~$ echo 'eval "$(anyenv init -)"' >> ~/.bashrc
stardust✨stardust:~$ exec $SHELL -l
stardust✨stardust:~$ anyenv -v
stardust✨stardust:~$ anyenv install --init
stardust✨stardust:~$ anyenv --version
anyenv 1.1.5-1-g5c58783
```

# pyenvのインストール

```
stardust✨stardust:~$ sudo apt-get install gcc make libbz2-dev libreadline-dev libssl-dev zlib1g-dev libsqlite3-dev libffi-dev liblzma-dev
stardust✨stardust:~$ anyenv install pyenv
stardust✨stardust:~$ exec $SHELL -l
stardust✨stardust:~$ pyenv install 3.13.7
```






