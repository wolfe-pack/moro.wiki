I will be using EC2 Ubuntu as a guide.

Sudo user:
* `sudo aptitude install git unzip default-jdk gnuplot`
* `sudo adduser moro`
* `sudo groupadd www-service`
* `sudo usermod -g www-service moro`

Moro user:
* `mkdir src; mkdir sw; mkdir doc; mkdir logs`
* `cd ~/sw; wget http://downloads.typesafe.com/play/2.2.4/play-2.2.4.zip; unzip play-2.2.4`
* `cd ~/doc; git clone https://github.com/wolfe-pack/wolfe-docs.git`
* `cd ~/src; git clone https://github.com/wolfe-pack/moro.git`
* In `crontab -e`, add
```
*/5 * * * * cd ~moro/src/moro && git -q pull origin master
*/5 * * * * cd ~moro/doc/wolfe-docs && git -q pull origin master
```
* In `~/src/moro/conf/application.conf` put the following:
```
moro {
 docRoot = "/home/moro/doc/"
 views.editor.enabled = false
}
```
* `cd ~/src/moro; ~/sw/play-2.2.4/play run`
* If that works, `~/sw/play-2.2.4/play start &> ~/logs/moro-'date +"%F-%T"'`