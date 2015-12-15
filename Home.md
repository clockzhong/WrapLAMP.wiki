Welcome to the WrapLAMP!

This project is used to help you to deploy an Apache service in a linux cloud server with PHP&Mysql support with only one script command: buildAll.sh. All the supportive work will be done in buildAll.sh.
Before calling buildAll.sh, you need ensure you linux server has the the supportive packages, if not, just execute the following commands in ubuntu:

sudo apt-get install cmake cmake-data libarchive13 liblzo2-2 libnettle4 libncurses5-dev libtinfo-dev libpcre3-dev libxml2-dev

After buildAll.sh execution, youinstall Apache, Mysql and PHP into ~/Work/Software