sudo apt-get update

sudo apt-get install mosquitto

sudo apt-get install mosquitto mosquitto-clients

sudo update-rc.d mosquitto defaults

(I'm not 100% sure you need this one but it won't hurt)

sudo /etc/init.d/mosquitto start

(only needed this time, as it should start automatically on reboot)

That will give you a mosquitto broker running on your pi

mosquitto_sub -d -t hello/world
