+ list install
    ```
    $ dpkg -l | grep [name]
    ```

+ remove lib
    ```
    $ sudo apt-get autoremove --purge [lib name]
    ```

+ zip

    ```
    $ zip -re filename.zip filename
    ```

+ 解壓 deb file

    ```
    $ dpkg -x xxx.deb <target dir>
    ```

## Command

+ `ln [-hs] <source file/dir> <target source/dir>`

    - `-s` Synbolic Link
        > 原檔案或目錄被砍掉時, 這個 link 就會失效

        ```
        # 在 $HOME建立一個連結, 連到 var/www/wpmu
        $ ln -s /var/www/wpmu $HOME/wpmu
        ```
    - `-h` hard link

## ubunut `apt update` fail

```
$ sudo sed -i -- 's/us.archive/old-releases/g' /etc/apt/source.list
$ sudo sed -i -- 's/security/old-releases/g' /etc/apt/source.list
$ sudo apt update
$ sudo apt install curl

# 更換公鑰
$ curl -L https://debian.datastax.com/debian/repo_key | sudo apt-key add
```
```
# 更換 DNS
$ sudo vi /etc/resolv.conf
    nameserver 8.8.8.8
```


# Net

+ [Linux Mint (Ubuntu)無法上網的解決方法](http://ahhafree.blogspot.com/2013/08/linux-mint-ubuntu.html)
+ [解決Ubuntu 14.04的enable wifi問題(ASUS F552CL)](http://sparkandshine.net/ubuntu-enable-wifi-problem-solving-14-04-asus-f552cl/)
+ [在Ubuntu 14.04.2上之後，Wifi停止工作](https://qastack.cn/ubuntu/596797/wifi-stop-working-after-while-on-ubuntu-14-04-2)
+ [ubuntu 偵測的到無線網路卻無法連線!](https://www.ubuntu-tw.org/modules/newbb/viewtopic.php?post_id=152612)

