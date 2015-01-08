As Visual Studio can have an impact on the overall stability of your system, I would recommend encapsulating it within a virtual environment such as VirtualBox.

Alternatively, you could skip this step, and [install Visual Studio directly](VS Installation).

#### [`Skip this step ->`](VS Installation)

### Getting started

I will be running on a Windows 7 Professional 64-bit machine, running another copy of Windows 7 Ultimate 64-bit in a virtual machine via Oracle VirtualBox. To follow along with these steps, you will need to:

- Obtain a DVD of Windows 7 64-bit (I don't think Professional or Ultimate will matter)
- [Download Virtual Box (~100mb)](https://www.virtualbox.org/wiki/Downloads)

### Starting VirtualBox

Choose to create a new virtual machine, using all of the default settings that go with a Windows 64-bit setup. I typically give it a little more memory, such as 2048 mb. Once started, it will ask you for an installation disk. Simply point it to your Windows 7 DVD that you downloaded above.

Pick all the default options and go grab a cup of coffee.

### Installing Internet Explorer 10 (or later)

When you have installed Windows 7 and have logged in to the desktop, go [here](http://windows.microsoft.com/en-us/internet-explorer/download-ie) to download the latest version of Internet Explorer. Version 10 is required, but I downloaded version 11 when writing this.

### Installing the virtual machine utilities (optional)

At first, you'll notice that your cursor lags a little bit and that the refresh rate is close to 12 fps. A virtual machine host such as Virtual Box and VMWare Workstation both ship with drivers for the client that enables various accelerations, mainly to enhance the interactivity of the cursor and refresh rate.

Let's install this now.

1. In Virtual Box, under Devices
2. Select `Insert Guest Additions CD Image`
3. A new CD will be mounted (by default to `D:`) and can be accessed through Windows Explorer
4. Go into the CD and execute `VBoxWindowsAdditions`
5. Click `Yes` whenever the installation wizard is requesting permission to install drivers
6. Reboot

#### [`Next: Writing hello world ->`](VS Writing `hello world`)