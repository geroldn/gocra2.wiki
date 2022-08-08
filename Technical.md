## Gocra technical documentation

### Argeweb VPS
debian 10  
postgres 14 (upgraded from 11)  
(mac: argeweb in /etc/hosts)

### Update/upgrade Debian

cat /etc/debian_version
10.10
sudo apt update && sudo apt upgrade
cat /etc/debian_version
10.12

### Install postgres 14
Did installation next to existing postgres 11 installation.  
https://computingforgeeks.com/how-to-install-postgresql-14-on-debian/  

install gnupg2:  
`sudo apt install gnupg2`  

Add a repository containing the desired package:  
`sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'`  

Import GPG kley:  
`wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`  

Update apt package index:  
`sudo apt -y update`  

Install:  
`sudo apt install postgresql-14`  

### upgrade to stack heroku-22 (from heroku-18)  
Stack heroku-18 is deprecated. This was the reason for upgrading to python 3.10 as well.  
`heroku stack:set heroku-22`  
Further documentation: https://devcenter.heroku.com/articles/stack  
