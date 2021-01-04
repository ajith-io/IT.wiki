# Kali Linux setup
Equipment List
Below are all the pieces that I made use of for this Raspberry Pi Kali Linux Guide.

# Recommended
 Raspberry Pi 2, 3 or 4

 Micro SD Card

 Power Supply

 Ethernet Cord or WiFi dongle (The Pi 3 and 4 has WiFi inbuilt)

Optional
 Raspberry Pi Case


#  Installing Kali Linux to your Raspberry Pi
1. To begin, we need to first download the Kali Linux image from the Offensive Security official download page.

On the download page locate the “RaspberryPi Foundation” drop-down box then download the version of Kali Linux for your Raspberry Pi.

For this guide we downloaded the “Kali Linux RaspberryPi 2, 3 and 4 32bit” image from their website.

If you are using a Raspberry Pi 2 or the Raspberry Pi 3, Kali does offer a 64 bit version of their modified operating system.

2. To write the Kali Linux image to an SD Card, we will be making use of a piece of software called Etcher.

You can obtain Etcher by going to their official website and downloading the software.

Once you have installed the Etcher software to your device, you can proceed on with this guide.

3. Begin by opening up the Etcher software on your device.

With Etcher open, click the “Select Image” button to open up the native file browser.


Using the file browser, locate where you have the image and select it.
Etcher Select Image
4. Next, click the “Select drive” button.

In this dialog find the SD card that you want to write then image to.

Make sure you select the correct drive as this process will wipe all content on that card.

Etcher Select Drive

5. To write the image to your selected SD card, go ahead and click the “Flash!” button.

This process can take some time, as it validates the SD card after writing the image.

Flash to the SD Card
 The Kali Linux Interface
1. The Kali Linux distribution for the Raspberry Pi comes with its own GUI, so you are not required to interact with it purely using SSH.


Upon booting the operating system, you will be greeted by the following screen. You can log in using the username “kali” and the password “kali“.

Pi Kali Linux Login Screen
2. Upon logging into Kali Linux on your Raspberry Pi, you will be greeted by the following desktop interface.

From this interface, you can easily find all the applications that are installed by default on the Kali Linux distribution.

Feel free to explore a bit as there are quite a few tools set up by default.

Raspberry Pi Kali Linux Desktop

 Diving into Kali Linux
In the next couple of sections, we will go into details on some of the things you can do with your newly installed Raspberry Pi Kali Linux setup.

 Logging into Kali Linux
1. To be able to login to Kali Linux you will have to use a different default username and password. These are both different from what is used with the typical Raspbian installation that most Pi users will be familiar with using.

To login to your newly installed operating system, you will need to use “kali” as the user, and “kali” as the password.

2. The first thing you will want to do after logging into your Raspberry Pi is to change the user’s password away from “kali“.

To do this, you will need to run the following command.

passwd