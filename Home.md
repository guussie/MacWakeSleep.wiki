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


