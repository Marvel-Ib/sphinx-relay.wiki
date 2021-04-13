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

![umbrellog](https://lh3.googleusercontent.com/lnx7qIQ2q9aqT_pjP2dvgdaEJWZ2_ZZ1f0dn8X_avFR9oE9SP77MrN4_SwFqS9mDw3kQ_H6VtAgOa3R94A6VciOE4VuEjaQg-E57TiA46-OzzlWeB2ZwJjjAxjP0O8zz_T-5tvPdu4i-Pp71_A8dFBKrnRb-ye2HKCwMhpFzuRLSATJs3HHVA6O70ovF5eKCf0q_bWzFe8_JiyoHHxF5oRun2ZgNLSX8d3r1syBXUEQse0KxNPoTtEe4ELHRKO8OxE-rL74DtDTtg76PF26pnck-3dIN2kzbh2lG3vsRFSyqg6R5KaNZUzFJCGwFt7KGP3cDOhPvvLEctehfEimay_4UdxsAtXViCvBj-_vcBljnZs3gi8nJiGij3BvbgGAc1Fz-2AruzWrg2eB7HjrMN60MSudL9id57DQyeKd_vw2IjXU8G_8yIUwMCnT2GPbT5TMie2pm-yLvpF3sN--gKr4AL92J51IF0FvWM3Dj8izH0d-SxNhVlKDY18ICR1kFsFa2ROb3oowRKV8ay_qTg0i_RZchp-cmq1PTrNqGis6Nwa-YNp3G0pSZm2rPcjTpGWw5nk9OJYfp-_Z2wqsuEu2ofEa5jHwmsuSwvoPbNGRj97_5E_AeSIcrokCAzyR4Wb4H_fHQ5s_qH3vXLh407jGqurAUpAWROgEqkIB3oAd_4Ze28d228A3OOhA1mX7RhmEIoiN4DwSKDsA-1UAoV4I=w1162-h943-no?authuser=2)