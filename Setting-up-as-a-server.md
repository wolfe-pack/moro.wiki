I will be using EC2 Ubuntu as a guide.

Sudo user:
* `sudo aptitude install git default-jdk gnuplot libgfortran3 wget tar`
* `sudo adduser moro`
* `sudo groupadd www-service`
* `sudo usermod -g www-service moro`

Moro user:
* `mkdir src; mkdir sw; mkdir doc; mkdir logs`
* `cd ~/sw; wget https://dl.bintray.com/sbt/native-packages/sbt/0.13.8/sbt-0.13.8.tgz; tar -xvzf sbt-0.13.8.tgz`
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
 views.editor.enabled = false
}
```
* `cd ~/src/moro/public/docs; ln -s ~/doc/wolfe-docs`
* `cd ~/src/moro; ~/sw/sbt/bin/sbt run`
* If that works, `~/sw/sbt/bin/sbt start &> ~/logs/moro-'date +"%F-%T"'`