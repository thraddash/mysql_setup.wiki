[root@localhost ~]# cat /etc/redhat-release
CentOS Linux release 7.3.1611 (Core)

[root@localhost ~]# yum repolist all |grep mysql
[root@localhost ~]# rpm -qa |grep mysql

[root@localhost ~]# mysql --version
mysql  Ver 15.1 Distrib 5.5.52-MariaDB, for Linux (x86_64) using readline 5.1

## uninstall mysql ###
[root@localhost ~]# yum remove mariadb mariadb-server
[root@localhost ~]# rm -rf /var/lib/mysql 

If your datadir in /etc/my.cnf points to a different directory, remove that directory instead of /var/lib/mysql
rm /etc/my.cnf
Optional step: rm ~/.my.cnf

### Install mysql ###
[root@localhost ~]# yum localinstall https://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm
[root@localhost ~]# yum install mysql-community-server

[root@localhost ~]# mysql --version
mysql  Ver 14.14 Distrib 5.7.19, for Linux (x86_64) using  EditLine wrapper

## stop mysql version 14.14 distrib 5.7.17 ##
[root@localhost ~]# service mysql stop
[root@localhost ~]# systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"
