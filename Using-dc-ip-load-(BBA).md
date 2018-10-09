# Setting up dc-load-ip for network builds.

This is a tutorial to get DC-TOOL-IP running on linux.
My setup has the dreamcast is connected directly to my computer, no router in between.

## Dreamcast side
Get DC-LOAD-IP 1.0.4 from this source - http://download.sizious.com/dc/dctool/dcload-ip-1.0.4.7z

This is selfboot .cdi image. I've burned it with imgburn without any problem.

Next, boot DC-LOAD-IP in your dreamcast, with your BBA connected in order to get your BBA mac adress.

The third line is your MAC adress. It should look something like 00:04:5d:2a:0f.
Note that down we'll need it later.

## Computer side
We'll use the arp fonction to get your computer to "give" an IP adress to your Dreamcast based on its mac adress. In a terminal, enter:

` sudo arp -s [local IP adress] [MAC adress]`

`[local IP adress]` is any valid IP adress that you want to assign to your dreamcast
`[MAC adress]` is your dreamcast's MAC adress, look at step 2.

the local IP adress should be in the same range as your network. in my setup, my ethernet port is set on port 192.168.5.100. the [local IP adress] is 192.168.5.99.  if you don't know your network range, you can use `ifconfig` in a terminal to find out. I wont cover this here.

At this point, you should be able to see if your dreamcast is connected, a simple ping command should do the job. Make sure you dreamcast is powered on.
`ping [local IP adress] <- replace this be the adress you assigned in step 3.`
you should get a message like : 64 byte from [local IP adress] .... blabla ... time=xx ms

Let's upload a file using DC-TOOL-IP now!I'm currently using a [pre-compiled dcload-ip](http://napalm-x.thegypsy.com/adk/dc/dcload-ip/index.html) which seems to work fine.

You can now use that tool to send your file to the DC. Make sure you dreamcast is running the DC-LOAD-IP DC we've used earlier. I've renamed the program to dc-tool-ip for simpler access.
`dc-tool-ip -t [local IP adress] -x /path/to/your/.bin/of/.elf/file`

You can always run dc-tool-ip without any command to get some info on how to run it.

## EXTRA STUFF:

*So, you need to know that the arp command used on step 3 will need to be entered everytime you relog/shut down the dreamcast. I've added it to my environ.sh script, but I'm sure there's other way for it to be more "automated"

*You can add a line to your host file in order to replace [local IP adress] to a more friendly name. I've done it using : 
[code]sudo nano /etc/hosts[/code]
then adding the line :
[code]dreamcast [local IP adress][/code]
you can now use the name dreamcast (or whatever you named it in front of the [local IP adress]) instead of the adress.
_Other info at [CubicVR](https://github.com/cjcliffe/CubicVR/wiki/Dreamcast:-dc-load-ip)_