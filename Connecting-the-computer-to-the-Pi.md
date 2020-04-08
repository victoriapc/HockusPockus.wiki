
Connect the Pi to the computer with an Ethernet cable. In your _Network Connections_, edit the wired connection. Under the *IPv4 Settings* tab, select **Shared to other computers** as the preferred method. Save the changes.

To access it, you need to find the IP adress of your Pi.

    hostname -I

From your computer, you can connect to your Pi with (your password will be needed):

    ssh name_of_your_pi@ip_adress

> name_of_your_pi: ex. hockus is the name in hockus@pockus

> ip_adress: found with hostname

You're now able to access to your Pi from your laptop. Follow this [tutorial](https://askubuntu.com/questions/1164074/how-to-connect-to-wifi-using-just-the-terminal) if you ever have problem connecting to Wifi.