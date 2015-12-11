Nagios uses **active checks** and **passive checks** to do its work.  **Active checks** are plugins run on the Nagios server, and are _actively_ run by Nagios based on the schedule set in the Nagios configuration files.  **Passive checks** are run by remote hosts, and their results are sent back to the Nagios server for processing.  Nagios uses an **external command file** for this work, and the plugin that writes to this file is [NSCA](http://exchange.nagios.org/directory/Addons/Passive-Checks/NSCA--2D-Nagios-Service-Check-Acceptor/details).  NSCA is a daemon that is installed separately from Nagios and RNagios.

[There is a Nagios add-on called [NRDP](http://exchange.nagios.org/directory/Addons/Passive-Checks/NRDP--2D-Nagios-Remote-Data-Processor/details) which aims to replace NSCA; RNagios does not currently work with it.  If there is enough interest (or I have to eventually deal with it myself), I might add NRDP support into RNagios.]

Next: [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)

Previous: [RNagios](https://github.com/Snapman/rnagios/wiki/RNagios)