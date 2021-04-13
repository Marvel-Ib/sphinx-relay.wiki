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
`sudo tail -f /var/log/syslog.1 | grep sphinx`

or

`sudo tail -f /var/log/syslog | grep sphinx`

### For Umbrel 

To check the logs in your Umbrel, you can log in to your Umbrel dashboard, go to Settings, click on the 3 dots and “view system logs”

![umbrellog](https://lh3.googleusercontent.com/LVJb48Prrh7THIyTqRqC4efvJA06L9OtKB5HRQCzWSlO0V-PofVGJLUi5ZcFboykeDH8J4eWFQ9qyT-jv0_PoOKIRoW9C8TeYYC9WLCAIx5eMfTdwMXMRuSwhXHeQicpcMRBxV4sdRqriigr-c0hQgNIHJBONdKWo6lkmDwRJnBqqBwW8kI0XmOb__Nu5BDbyh0EhMFMp9ARB7g0oXvzxlhLX6xQulPY2Xr3ZYdtANWZDmSj-FDX-CQY0QFmyH-MXHXj9yE9k07PzYGwizCXTfBn_EeJLF2tYzuGH4mvrs5CQCJRpnyv2crmqU4LMt02XQDPRnAONeHQs81EOr8fj006x7yx_ILnpu4cdgpshbuf5321wFBEkl0H3Tf-6WdkFCuiYX8LTlim89dw1-_LMVad693WYQBSjCKiaeiYHE9TyRy5VvhWZ7dElq4vGZj7XbFmPnZsOq62N5CMbyK0lxGjpnyo1kGRrFHdp4zXQW8yXkco9mUNXQm7J3vfEDojnQ675hYNMJz_rmlAlMyWdP2x-NeOCoCB241erpuXNU0EY5MODEiJA_4WtV7490JuCcArOg1rkhosCuJyVHslSCPSXTE6iJG8xiiQhFC-ECE4nim30g788FmhRyrjwsPkaTkpx--5nnSnTdqk8JBINCxehUjXnzAMDTB6GzoN4HxcNXcnZiTy7CEnCd4xD7MBYCO4fNf7BtUizrjR0h9wGbY=w1930-h572-no?authuser=2)

Or alternatively you can visit this url (if you are connected to the same network);

`http://umbrel.local/logs/?filter=sphinx-relay`


***


# Once you are in Sphinx

## Can't see messages in tribes?

### Is the bolt showing orange or green? 

![boltcolor](https://lh3.googleusercontent.com/L86GI37rhpZSVC-Ihwme3H8c6BUTsLGhadbh7_VlVt2yltnlgAS23hWP-N929M0-2iVH6Ehz5dPA8r2VNImdapI86x8FxPDGLYCpnqxhXRxStn1mPbYhpN9YWm2gD72c8_jeg8xXeTks1Cd3IL2REaLFApe10uWz2BuJdZCpee5Mh0ya71RVIVibGcEndIbccZubZuxXOqV-l95m7aBdwEbDuYzGdybUpoSHw5sSifM4LcUwYsqNEHS1ARPhGUCmiwB3HYuwcxtVXTbT21W35oHbkjYSwjOsaM9x6OMRO6mobE0EBfaTmfACUJLHpyxROvbrPpBcryLCjyqenzxfGzWKtVadmiYoUxmCz1pTgGSWbRhIigTFcnu55Rf_WQm3p39k1H_HiHqjGmlN-phHCyr2KaWRFUGGNJoPyajuJCUIQjkk74o1MxyoyfhW14AmxfaXW7yR_hmwQV7V4zMzUb5kHO8ecfsXm3UvlX6PE1Ip0oiOONdK31FdQbKyfuwgmXkVk5egv8vNEg6xobm6SwxW3biNq8l3r1lRtGq7QhyflrDmqrCoXhmtuhGdzytcu5JCW3zZ4TwBObL1IAVNWfeB28OSU96wj3nkLxI4dROIWcKUOblPrYeZrt77aSSz7Ni2_vY1wwn23bSCm-mbxWLIrYEjUy-WDupjYeHkMhWPuN8By2qR9bRRQcC1jWf-g9ErYlXU8inwm_iLbmMPg84=w1150-h132-no?authuser=2)

There will be two different bolts in Sphinx app;

1. The one next to your sats shows **connection status of your node**. 
2. Other one, appears in chat box of other people or tribes and shows **connection status of your node to other nodes.**

If it is green, **leave the tribe and rejoin.**

If it is orange, **it is a routing issue** and there might be a few different reasons. Try following;

* Ideally solution would be opening a channel with our nodes and lowering routing fees to 0. Voilá, enjoy free messaging on Sphinx. 
* Detailed instructions can be found here to open a channel; [Open a channel manually](https://github.com/stakwork/sphinx-relay/wiki/Open-a-channel-manually)

 

