[![Gem Version](https://badge.fury.io/rb/rnagios.png)](http://badge.fury.io/rb/rnagios)

Welcome to my Nagios plugin gem for Ruby.

I created this gem because I set up a Nagios monitoring server at work, and I wanted a library that would allow me to focus on how to monitor the service and not how the status output should be formatted to make Nagios happy.

To install RNagios:

    gem install rnagios

This gem primarily handles the formatting of a Nagios plugin check so that you don't have to.  Whether you are reporting statuses on the Nagios server (**active checks**) or on remote servers (**passive checks**), Nagios wants the information you give it to be in a specific format.  I created a gem that takes care of these formats, and I just tell it what kind of status I am returning.  The gem does the rest.

With that in mind, how do you create a Nagios plugin with this gem?  Explaining a few concepts is in order first.

Next: [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)