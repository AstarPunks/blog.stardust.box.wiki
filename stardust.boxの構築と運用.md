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

# Hugoでブログを構築する




