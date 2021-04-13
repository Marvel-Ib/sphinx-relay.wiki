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

### For Umbrel 

To check the logs in your Umbrel, you can log in to your Umbrel dashboard, go to Settings, click on the 3 dots and “view system logs”

![umbrellog](https://lh3.googleusercontent.com/uNZrnN1Sr-24nh4cxvKc22KO4EGdhFxZZrRuQ2aGwqOHbN1EOfpkrHHQByouNGwdyE4t1NgIoPD6tWDaVB8PWQj_w4txl0lvnLnBjncrMKuPE7-FOutc6HZqtX6oxh-NNfv3DObAB5WRevABMdlDOyaFjrN4h7vCWIDIkz4-XUToFAmGUUVI1sdSTjnAWPlbCuWM7sgyaOwJXzVLJC7F0c9F9-PXCV7zZ9RX5oJQTLMmcAQ0r5PcBqrWfGt70D_Yb1ap6M9tqYGT5y5OBRXvHAyMQ88iZZGgVO3DG1JdMut-kt-mR4DCcceL3Rg3u2kDklhQDY9kAGkVGLcdGmXNcnY2VRWByznzE1wS_BEoiCOLyGSyqCYf8nHJMmRK2bQog1pWNgp7uUnJeJ6jqd2HcrNqnYt_5UrYJgKd8CdHodvQwLRD1djDy-GVL1tXucS-1HF3Z8ZRqNF4rQEDt5S64-LpdsQPaHSqfXFMqi9nV25gK0HpM1iq1CVLGVIczKHV4g83P1de2lrC5KOhoZsGFuBkphL_U-FzkZojtlnKt3Dx16cB9MZFI1p34KGqlXqtZckCveSLVPL_WkroxUfYOelF1Sh8EVAlAZkJhoAdPEPvPd1TebRZa_Nh96n0O_xeAxiTnGhSbyMwQtrypnoCzFxTFXNYNnIspI1kguhUbwu5q5iE8YP-kWfg-iWac2g0IZSIzarzxlt-GLHUx3UdqQo=w1942-h1294-no?authuser=2)