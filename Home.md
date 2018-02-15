Welcome to the MacWakeSleep wiki!

This is an attempt to create a system that will Sleep or Wake an older Mac that does not support Bluetooth 4.


Newer Macs support Bluetooth 4.0 and therefore support applications that will automatically wake or sleep a Mac when you approach the machine with your (i)Phone.

This Wiki explores the options to create a system that will offer the same functionality for an older Mac that does not support Bluetooth 4.

The general idea:

**Use a Raspberry Pi to send appropriate commands to the Mac.**

Chances are that you have a Raspberry Pi based server close to your Mac that is performing certain background tasks. Some ideas for such applications can be found in my other repositories.

The Raspberry Pi will be equipped with a Bluetooth dongle and will estimate the proximity of your phone to the RPi (and hence the Mac.

The Raspberry Pi will then issue appropriate commands to the Mac.

It is quite easy to put the Mac to sleep using ssh.

However, to wake up your Mac in the appropriate way is more difficult.

We will investigate the following approach:

- a sleeping MAC will wake up when you use an IR remote control. By pressing the menu button on the remote control, a Mac will wake up and the screen will light up. This is different from wake-on-lan. Wake-on-lan will wake up the computer for ethernet access, but without lighting up the screen. For our purpose, we want to wake up the MAC and light up the screen. Eventually we also want to log in automatically and we will explore if this is possible.

- the RPi will detect the proximity, then issue an appropriate command through an IR transmitter to wake up the Mac.

# Putting the Mac to sleep

Source: [putting a Mac to sleep through ssh](http://osxdaily.com/2012/03/14/remotely-sleep-mac/)

The Raspberry Pi is on the same network as the Mac. Ideally, you want to create a fixed IP address for the Mac. There are other resources that deal with this question. We will assume here that we know the IP address of the Mac.

We first log into the Mac:

    ssh username@192.168.1.xx

Then we put the machine to sleep:

    osascript -e 'tell application "System Events" to sleep'

Once this works, we want to make sure that we can automate this process and the most important step is to automate the login with the appropriate password.

We need a helper application:

    sudo apt-get install sshpass

Now issue the command:

    sshpass -p your_password ssh user@hostname

Once this works, we can create a bash file that will automate the login and putting the Mac into sleep mode, but first we need to create a helper script on the target machine. On the target machine, open Terminal and create the helper script as follows:

    nano sleepmac.sh

Paste the following text into the file:

    #!/bin/bash
    osascript -e 'tell application "System Events" to sleep'

Make the file executable by changing the permission as follows:

    sudo chmod +x sleepmac.sh

Now run the script to check whether the computer sleeps upon execution.

    bash ./sleepmac.sh

If you Mac sleeps upon execution, everything is OK.

Now go back to the Raspberry Pi and create another script that will log into your Mac and execute the helper script:

    sudo nano put_mac_to_sleep.sh

Enter the following text:

    #!/bin/bash
    # ------------------------------------------------------------------
    # [Author] Title
    #          Description
    # ------------------------------------------------------------------
    
    sshpass -p your_password ssh user@hostname '/Users/your_user_name/sleepmac.sh'

Save and make the file executable:

    sudo chmod +x put_mac_to_sleep.sh

Run this script and check whether it works properly:

    bash put_mac_to_sleep.sh

Your Mac should now sleep.

# Waking up the Mac

To control an IR device from the Raspberry Pi, we need to install LIRC:

    sudo apt-get install lirc

Configure lirc:

    sudo nano /boot/config.txt

Add the following lines to the file:

    dtoverlay=lirc-rpi
    dtparam=gpio_in_pin=23
    dtparam=gpio_out_pin=10

ctrl-x, y, enter.

Attention: in the latest Raspbian version you need to define both gpio pins, even if you don't use both. Failing to do so may result in unexpected behaviour.

Change the pin numbers according to your hardware choices.

Some more configuring:

    sudo nano /etc/lirc/hardware.conf

Make sure the contents looks like this:

    LIRCD_ARGS="--uinput"
    DRIVER="default"
    DEVICE="/dev/lirc0"
    MODULES=“lirc_rpi"

ctrl-x, y, enter.

[placeholder]

So now we can wake up and put to sleep the Mac. The next step will deal with the Bluetooth proximity and the triggering the execution of the bash script that we have created.
 

