<div align="center">

<img src="https://dualityvpn.io/icon-192.png" width="96" height="96" alt="Duality VPN">

### A whole VPN service, in the open

</div>

Duality VPN is a working VPN service: apps in the App Store and on Google Play, a site, a backend
and the servers behind them. All of it is built from the six repositories here.

We publish the code so that you can check what the apps and the servers do with your data instead
of taking our word for it. Every README lists what is stored, what is logged and what is sent to
other services, with the file behind each statement.
[See what a server keeps](https://github.com/dualityvpn/node#privacy-and-security-facts)

We also publish it so that nobody starting a VPN service has to write these parts again. Accounts
and payments, traffic limits, regions with connections spread over their servers, two-hop routes,
clients for iOS, macOS and Android, a site with checkout, and one configuration shared by all of
them are already here, with the parameters a running service uses.
[Run your own](https://github.com/dualityvpn/backend/blob/HEAD/docs/SELF_HOSTING.md)

| Repository | What it is |
|---|---|
| [backend](https://github.com/dualityvpn/backend) | The API: accounts, plans, payments, traffic limits, regions and servers, client configuration |
| [node](https://github.com/dualityvpn/node) | A VPN server: a Go gateway in front of Xray |
| [ios](https://github.com/dualityvpn/ios) | The iPhone, iPad and Mac app |
| [android](https://github.com/dualityvpn/android) | The Android app |
| [site](https://github.com/dualityvpn/site) | The website: public pages, account area, checkout, Telegram Mini App |
| [config](https://github.com/dualityvpn/config) | Products, prices, plans and interface strings for every client |

The backend is under AGPL-3.0, with a commercial licence on request; everything else is under
GPL-3.0. The Duality VPN name, logo and artwork are not licensed under either.

---
[Get Duality VPN](https://dualityvpn.io) • [App Store](https://apps.apple.com/app/id6752567973) • [Google Play](https://play.google.com/store/apps/details?id=com.fprojects.duality)
