**Welcome to the cremalink Wiki!**

`cremalink` is a Python library and local server implementation designed to interface with coffee machines (De'Longhi and potentially others) via the Ayla Networks cloud or directly over the local network.

This documentation is intended for developers who want to build applications (like Home Assistant integrations, CLIs, or custom dashboards) on top of `cremalink`.

**Core Features**
- **Cloud Control:** Communicate with your device anywhere via the Ayla Networks API.
- **Local Control:** Run a local server to communicate directly with the machine over LAN for lower latency and offline control.
- **Device Profiles:** Easily extensible JSON profiles for different machine models.
