[![Gem Version](https://badge.fury.io/rb/rnagios.png)](http://badge.fury.io/rb/rnagios)

Welcome to my Nagios plugin gem for Ruby.

I created this gem because I am setting up a complete Nagios monitoring infrastructure at work, and I wanted a library that would allow me to focus on how to monitor the service and not how the status output should be formatted to make Nagios happy.  The code in this gem is universal to all users of Nagios, and does not contain any proprietary monitoring code of any kind.  This gem is licensed under the [GPL v3](https://www.gnu.org/copyleft/gpl.html).

To install RNagios:

    gem install rnagios

This gem is all about handling the formatting of a Nagios plugin check so that you don't have to.  Nagios has specific formats it wants you to adhere to in order to correctly report host and service statuses.  Whether you are reporting statuses on the Nagios server (**active checks**) or on remote servers (**passive checks**), Nagios wants the information you give it to be in a specific format.  I personally don't care for the formats, so I created a gem that takes care of that for me.  I just tell it what kind of status I am returning, and the gem does the rest.

With that in mind, how do you create a Nagios plugin with this gem?  A few concepts are in order before we show you how to create Nagios plugins.

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)
- [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)