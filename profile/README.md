<div align="center">

<img src="https://dualityvpn.io/icon-192.png" width="96" height="96" alt="Duality VPN">

### A whole VPN service, in the open

</div>

Duality VPN is a working VPN service: apps in the App Store and on Google Play, a site, a backend
and the servers behind them, all built from the six repositories here.

The code is published so that you can check what the apps and the servers do with your data, and
so that nobody starting a VPN service has to write these parts again: accounts and payments,
traffic limits, regions with connections spread over their servers, two-hop routes, clients for
iOS, macOS and Android, a site with checkout and one shared configuration, with the parameters of
the running service. Every README lists what is stored, what is logged and what is sent to other
services, with the file behind each statement.
[See what a server keeps](https://github.com/dualityvpn/node#privacy-and-security-facts) ·
[Run your own](https://github.com/dualityvpn/backend/blob/HEAD/docs/SELF_HOSTING.md)

| Repository | What it is | Licence |
|---|---|---|
| [backend](https://github.com/dualityvpn/backend) | The API: accounts, plans, payments, traffic limits, regions and servers, client configuration | AGPL-3.0; commercial licence on request |
| [node](https://github.com/dualityvpn/node) | A VPN server: a Go gateway in front of Xray | GPL-3.0 |
| [ios](https://github.com/dualityvpn/ios) | The iPhone, iPad and Mac app | GPL-3.0 |
| [android](https://github.com/dualityvpn/android) | The Android app | GPL-3.0 |
| [site](https://github.com/dualityvpn/site) | The website: public pages, account area, checkout, Telegram Mini App | GPL-3.0 |
| [config](https://github.com/dualityvpn/config) | Products, prices, plans and interface strings for every client | GPL-3.0 |

---
[Get Duality VPN](https://dualityvpn.io) • [App Store](https://apps.apple.com/app/id6752567973) • [Google Play](https://play.google.com/store/apps/details?id=com.fprojects.duality)

<sub>The Duality VPN name, logo and artwork are not licensed under the licences above.</sub>
