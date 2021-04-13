You can find answers for frequently asked questions! 

# Before we start;

Make sure that your software is all updated (Umbrel/myNode/Raspiblitz) including Relay and Sphinx. 
> You can find latest version of Sphinx in [App Store](https://www.apple.com/app-store/) and in [our website.](https://sphinx.chat/)

# Android

### Android connection is not working over Tor? 
* Android requires Orbot (In the Play Store) to establish a connection with Relay over Tor”
* Make sure that you are using Orbot in **VPN mode.** 
* Sphinx app in VPN
* Settings in Orbot, disable “Prefer IPv6 Connections”

# Windows 

### Windows connection is not working over Tor? 
* Tor only routes traffic within the browser over TOR. So, Tallow is a more "general" solution that affects all traffic from the Windows machine. 
* Make sure that you are using [Tallow](https://reqrypt.org/tallow.html) to route the traffic over Tor.


# How to check logs?

### For MyNode and Raspiblitz 
`sudo tail -f /var/log/syslog.1`

or

`sudo tail -f /var/log/syslog`

### Umbrel 

To check the logs in your Umbrel, you can log in to your Umbrel dashboard, go to Settings, click on the 3 dots and “view system logs”, same with myNode on yours and show what a log looks like for example, remember you can add the grep command too