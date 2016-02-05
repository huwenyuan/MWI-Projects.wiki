#####Network Teaming in CentOS
url: http://www.tecmint.com/ethernet-channel-bonding-aka-nic-teaming-on-linux-systems/

#####Install mysql on Centos 6.5
1. Check whether the MySQL is already installed  
   `$ yum list installed | grep -i mysql`
2. To remove Old MySql  
   `$yum remove mysql mysql-*`
3. Add EPEL and REMI Repository  
   `$ rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`  
   `$ rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm`
4. Install MySQL server  
   `$ yum --enablerepo=remi,remi-test install mysql mysql-server`
5. Start MySQL service  
   `$ service mysqld start`
6. Create password for MySQL server  
   `$ /usr/bin/mysqladmin -u root password 'root'`

#####MySQL directory on CentOS:
```
  /usr/bin: Client programs and scripts  
  /usr/sbin: the mysqld server  
  /var/lib/mysql: log files, databases  
  /usr/share/info: Manual  
  /usr/share/man: Unix manual pages  
  /usr/indlude/mysql: include files  
  /usr/lib/mysql: Libraries  
  /usr/share/mysql: Miscellaneous support files  
  /usr/share/sql-bench: Benchmarks
```

####Reset Mysql root password
Refer to: http://crashmag.net/resetting-the-root-password-for-mysql-running-on-rhel-or-centos  
```
  $ sudo /etc/init.d/mysql stop  
  $ sudo mysqld_safe --skip-grant-tables &  
  $ mysql -u root  
  $>use mysql;  
  $>update user set password=PASSWORD('root') where user='root';  
  $>flush privileges;  
  $>quit  
  $ sudo /etc/init.d/mysql start  
```

#####Auto start MySQL on CentOS startup
  `$ chkconfig --levels 235 mysqld on`

#####Install JDK 7 on CentOS
1) use yum to install OpenJDK 7:  
  `$ yum install java-1.7.0-openjdk`
2) use rpm to install Oracle JDK, first download from Oracle website:
  `$ rpm -ivh jdk-7u55-linux-x64.rpm`

#####Java directory on CentOS
  `/usr/java`

#####Install OpenMQ on CentOS
1) Download OpenMQ 4.5 for linux from [here] (https://mq.java.net/downloads.html)  
2) Extract to `/home/nms/Setup` folder  
3) `$ su`  
4) `$ export JAVA_HOME=/usr/java/jdk1.7.0_55`  
5) `$ . installer`  
6) Set installation directory: `/usr/MessageQueue`

#####Run OpenMQ on CentOS:
1. Open port 7676 on CentOS  
   1) `sudo vi /etc/sysconfig/iptables`, add line:  
      `-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 7676 -j ACCETP`  
      before COMMIT  
   2) restart firewall:  
      `$ service iptables restart`  

2. goto dir `/usr/mq/MessageQueue/mq/bin` 
   `$ . imqbrokerd -reset messages -Dimq.hostname=192.168.2.32`  

3. For CentOS 64-bit  
   need to modify imqbrokerd file, in line 92, change **192m** to **228m**  

4. Add host config:  
   in `/etc/hosts` file, add  
   `192.168.20.61 NMS-Server-1`  
   `192.168.20.62 NMS-Server-2`

#####Install Net-SNMP on CentOS
>sudo yum install net-snmp-perl

!! CANNOT USE:
>sudo yum install perl-Net-SNMP


Open port 162 on CentOS:
========================
Add line:
-A INPUT -p udp --port 162 -j ACCEPT
in /etc/sysconfig/iptables file


Check port 162 is Opened:
=========================
>grep 162 /etc/services



Some Linux Command:
===================

1. Change user's access right to a file:
   >sudo chmod 666 filename
   4 - read, 2 - write, 1 - execute

2. Reset user's password
   >su
   >passwd username

3. Use vim to convert file to unix format:
   :set ff=unix

4. Install telnet on CentOS:
   >yum install telnet telnet-client -y


Modules need to be installed on CentOS:
=======================================
1: >yum install net-snmp-perl
2: >yum install perl-DBI
3: >yum install perl-DBD-mysql
4: >yum install perl-Log-Log4perl


Test Generate Trap locally:
============================

>snmptrap -v 2c -c public localhost '' snmpTraps SNMPv2-MIB::sysLocation.0 s "Just Here"



## FullVision TRAP OID:
1.3.6.1.4.1.11.2.17.1.0.58916872

## UEM TRAP OID:
1.3.6.1.4.1.161.3.10.104.1


Network configuration for NMS1 and NMS2:
========================================
use "System" - "Preference" - "Network Configuration"

For NMS1:
---------
eth0:
* IP: 192.168.22.61
* GW: 192.168.22.254 (default)

eth3:
* IP: 192.168.20.61*
* GW: 138.75.180.95/32 via 192.168.20.254
      138.75.180.85/32 via 192.168.20.254

