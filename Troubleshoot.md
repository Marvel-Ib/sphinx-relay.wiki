You can find answers for frequently asked questions! 

# Before we start;

Make sure that your software is all updated (Umbrel/myNode/Raspiblitz) including Relay and Sphinx. 
> You can find latest version of Sphinx in [App Store](https://www.apple.com/app-store/) and in [our website.](https://sphinx.chat/)

# Android

### React Native Android app connection is not working over Tor? 
* React Native Android app requires Orbot (In the Play Store) to establish a connection with Relay over Tor”
* Make sure that you are using Orbot in **VPN mode.** 
* Sphinx app in VPN
* Settings in Orbot, disable “Prefer IPv6 Connections”

Kotlin Android App supports TOR natively, **it does not require a TOR proxy.**

# Windows 

### Windows connection is not working over Tor? 
* Tor only routes traffic within the browser over TOR. So, Tallow is a more "general" solution that affects all traffic from the Windows machine. 
* Make sure that you are using [Tallow](https://reqrypt.org/tallow.html) to route the traffic over Tor.


# How to check logs?

### For MyNode
`sudo tail -f /var/log/syslog.1 | grep sphinx`

or

`sudo tail -f /var/log/syslog | grep sphinx`

### For Raspiblitz

Show the last 100 log lines (the -nX specifies the amount of lines)

`sudo journalctl -u sphinxrelay -b --no-pager -n100`

### For Umbrel 

After opening the Umbrel interface

`Settings > Troubleshoot`

***


# Once you are in Sphinx

## Can't see messages in tribes?

![boltcolor](https://sphinx-instructions.s3.amazonaws.com/troubleshoot/tribe-bolt-example.png)

There will be two different bolts in Sphinx app;

1. The one next to your sats shows **connection status of your node**. 
2. Other one, appears in chat box of other people or tribes and shows **connection status of your node to other nodes.**

### Is the bolt showing orange or green? 

* If it is green, **leave the tribe and rejoin.**

* If it is orange, **it is a routing issue** and there might be a few different reasons. Ideal solution would be opening a channel with our nodes and lowering routing fees to 0. Voilá, enjoy free messaging on Sphinx. Detailed instructions can be found here to open a channel; [Open a channel manually](https://github.com/stakwork/sphinx-relay/wiki/Open-a-channel-manually)

 

