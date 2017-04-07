#sudo apt-get update

#sudo apt-get upgrade

#sudo apt-get install screen mc vim git htop

### Oracle Java 8 Installation
#echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | sudo tee /etc/apt/sources.list.d/webupd8team-java.list
***

#echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | sudo tee -a /etc/apt/sources.list.d/webupd8team-java.list
***

#sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886

#sudo apt-get update

#sudo apt-get install oracle-java8-installer

#sudo apt-get install oracle-java8-set-default


Check your current Java version by opening a command line console and typing **#java -version**
***


#wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -
***
## Install Openhab Official Release

#echo 'deb http://dl.bintray.com/openhab/apt-repo2 stable main' | sudo tee /etc/apt/sources.list.d/openhab2.list

***
#sudo apt-get update

#sudo apt-get install openhab2

#sudo apt-get install openhab2-addons

#sudo systemctl start openhab2.service

#sudo systemctl status openhab2.service
  
#sudo systemctl daemon-reload

#sudo systemctl enable openhab2.service

## Service Control
Learn about the current service status

#sudo systemctl status openhab2.service
  
(Re-)Start openHAB (background service)

#sudo systemctl restart openhab2.service
  
Stop the openHAB background service

#sudo systemctl stop openhab2.service
  
Make openHAB automatically start after booting the Linux host

#sudo systemctl daemon-reload

#sudo systemctl enable openhab2.service

openHAB 2 Portal at http://openhab-device:8080 

