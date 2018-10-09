This tutorial has been tested on a new Linux Mint 19.1 install.

My dreamcast is connected directly to my computer, no router in between.

## Dreamcast side
Get a selfbooting version of [dc-load-ip](http://download.sizious.com/dc/dctool/dcload-ip-1.0.4.7z). I've burned this with imgburn without any problem.

Next, boot **dc-load-ip** in your dreamcast and make sure your BBA is connected in order to get your BBA mac adress.

Once the green screen appears, note down your MAC adress. It should look something like 

`00:04:5d:2a:0f:4d`

Note it down because we'll need it later.

## Computer side
We'll use the arp fonction to get your computer to "give" an IP adress to your Dreamcast based on its mac adress. In a terminal, enter:

` sudo arp -s [local IP adress] [MAC adress]`

`[local IP adress]` is any valid IP adress that you want to assign to your dreamcast

`[MAC adress]` is your dreamcast's MAC adress, look at step 2.

the local IP adress should be in the same range as your network. In my setup, my ethernet port is set on port 192.168.5.100 and my `[local IP adress]` is 192.168.5.99. If you don't know your network range, you can use `ifconfig` in a terminal to find out. I wont cover this here.

At this point, you should be able to see if your dreamcast is connected.

A simple ping command should do the job. Make sure you dreamcast is powered on.

`ping [local IP adress] <- replace this be the adress you assigned in step 3.`

you should get a message like : 64 byte from [local IP adress] .... blabla ... time=xx ms

## Testing your code
I'm currently using a [pre-compiled dcload-ip](http://napalm-x.thegypsy.com/adk/dc/dcload-ip/index.html) which seems to work fine.

You can now use that program to send your file to the DC. Make sure you dreamcast is running **dc-load-ip**. I've renamed the program to dc-tool-ip for simpler access.

`dc-tool-ip -t [local IP adress] -x /path/to/your/.bin/or/.elf/file`

You can always run dc-tool-ip without any command to get some info on how to run it.
The -c option is useful if you need to use files that are located on your pc. You can use them with the `/pc` path.


## Other info

The arp command used on step 3 will need to be entered everytime you relog/shut down the dreamcast. I've added it to my `environ.sh` script.

Also, you can add a line to your host file in order to replace [local IP adress] to a more friendly name. I've done it using
sudo nano /etc/hosts
then adding the line :
[code]dreamcast [local IP adress][/code]
you can now use the name dreamcast (or whatever you named it in front of the [local IP adress]) instead of the adress.

_Other info at [CubicVR](https://github.com/cjcliffe/CubicVR/wiki/Dreamcast:-dc-load-ip)_