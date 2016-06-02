#Hack, Tips and Tricks to help you set up Maker Projects

## Setting up a Raspberry Pi without a screen or keyboard

1. Setting up a Pi Zero without a screen a keyboard [here](http://blog.gbaman.info/?p=791)

2. You can do the same thing with a Raspberry Pi Model B using an Ethernet connection. You should put your workstation in “Share Internet Connection” mode and make sure you have Bonjour support (avahi on Linux). When the Pi is connected and booted you can connect using a command similar to `ssh pi@raspberrypi.local`.

  a. You can install Bonjour on Windows as follows:

> Bonjour Print Services for Windows

> The newest-and-shiniest version is only available in the iTunes installer. So one option is to simply install iTunes, even if you don’t plan to use it.
> Some users are understandably reluctant to install unneeded software. In that case, Bonjour 3 can still be installed with a little trick: download the iTunes installer but don’t run it. Using an archive utility like 7-Zip or WinRAR, you’ll discover there’s a separate Bonjour installer inside. Just extract and run that one piece, and you’re done!
Taken from [Adafruit](https://learn.adafruit.com/bonjour-zeroconf-networking-for-windows-and-linux/overview)

## Cloud Storage for Raspberry Pi

On a Raspberry Pi you can use Box.com as a cloud storage service via the webdav protocol
```shell
    sudo apt-get install -y  davfs2 # Answer yes to mount question
    echo \#https://dav.box.com/dav  /home/$USER/Box davfs user,noauto,uid=$USER,file_mode=600,dir_mode=700 0 1 | sudo tee -a  /etc/fstab

    sudo usermod -aG davfs2 $USER

    mkdir ~/.davfs2/
    echo "#https://dav.box.com/dav usere@mail boxpassword" >> ~/.davfs2/secrets 
    chmod 0600 ~/.davfs2/secrets
    mkdir ~/Box


    echo you will need to login again and edit /etc/fstab and ~/.davfs2/secrets
```


