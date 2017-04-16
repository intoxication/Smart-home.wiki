ifconfig

 uname -a

### Install WIFI Driver

 sudo wget http://www.fars-robotics.net/install-wifi -O /usr/bin/install-wifi

 sudo chmod +x /usr/bin/install-wifi

 sudo install-wifi -h

 sudo install-wifi 

***

To reach the console using SSH, use the following command to connect to the localhost interface on TCP port 8101:

ssh -p 8101 openhab@localhost


The default username/password is openhab:habopen, so enter habopen at the password prompt.

http://docs.openhab.org/administration/console.html







