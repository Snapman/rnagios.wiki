Welcome to my Nagios plugin framework for Ruby.

I created this gem because I am setting up a complete Nagios monitoring infrastructure at work, and I wanted a library that would allow me to focus on how to monitor the service and not how the status output should be formatted to make Nagios happy.  The code in this gem is universal to all users of Nagios, and does not contain any proprietary monitoring code of any kind.  This gem is licensed under the [GPL v3](https://www.gnu.org/copyleft/gpl.html).

This gem is all about handling the formatting of a Nagios plugin check so that you don't have to.  Nagios has specific formats it wants you to adhere to in order to correctly report host and service statuses.  Whether you are reporting statuses on the Nagios server (**active checks**) or on remote servers (**passive checks**), Nagios wants the information you give it to be in a specific format.  I personally don't care for the formats, so I created a gem that takes care of that for me.  I just tell it what kind of status I am returning, and the gem does the rest.

With that in mind, how do you create a Nagios plugin with this library?  A few concepts are in order before we show you how to create Nagios plugins.

# Concepts
Nagios uses **active checks** and **passive checks** to do its work.  **Active checks** are plugins run on the Nagios server, and are _actively_ run by Nagios based on the schedule set in the Nagios configuration files.  **Passive checks** are run by remote hosts, and their results are sent back to the Nagios server for processing.  Nagios uses an **external command file** for this work, and the plugin that writes to this file is [NSCA](http://exchange.nagios.org/directory/Addons/Passive-Checks/NSCA--2D-Nagios-Service-Check-Acceptor/details).  There is an add-on called [NRDP](http://exchange.nagios.org/directory/Addons/Passive-Checks/NRDP--2D-Nagios-Remote-Data-Processor/details) which aims to replace NSCA; RNagios does not currently work with it.  If there is enough interest (or I have to eventually deal with it myself), I might add NRDP support into RNagios.

## Active Checks
When you run a plugin on the Nagios server, you are running an **active check**, and Nagios wants you to format your status in a certain way.  Using RNagios, all you need to do is create an **ActiveStatus** object with the status information from your check.  The actual checking of the service is up to you.

### Active Check
    status = ActiveStatus.new
    begin
      # Perform service check here
      status.status = ActiveStatus::OK
      status.message = 'Server is glowing angelically'
    rescue StandardError => e
      status.status = ActiveStatus::CRITICAL
      status.message = "Server is melting"
    end
    status

## Passive Checks
There are two types of NSCA passive checks: **Host** and **Service**.  Each type of check has a status associated with it in RNagios: **NscaHostStatus** and **NscaServiceStatus**.  When you get the results from your service check, you create either a **NscaHostStatus** or **NscaServiceStatus**, populate it with the status information, and then `echo` that status to the `send_nsca` program on your remote host.

**NscaServiceStatus** is a subclass of **ActiveStatus**, which does not make sense from an object-oriented point of view (a passive status is a subclass of an active status?) but since the behavior of a passive service status is almost exactly the same as an active status, I break the OO rules with RNagios a bit.

### Passive Host Check
    status = NscaHostStatus.new
    begin
      # Perform service check here
      status.status = NscaHostStatus::OK
      status.message = 'Server is glowing angelically'
    rescue StandardError => e
      status.status = NscaHostStatus::DOWN
      status.message = "Server is melting"
    end
    status

### Passive Service Check
    status = NscaServiceStatus.new
    begin
      # Perform service check here
      status.status = ActiveStatus::OK
      status.message = 'Server is glowing angelically'
    rescue StandardError => e
      status.status = ActiveStatus::CRITICAL
      status.message = "Server is melting"
    end
    status

## Plugins
To create a functioning Nagios plugin, simply subclass the **Plugin** class, and implement the `measure` method.

    require 'rnagios'

    class MyPlugin < Plugin
      def measure
        # Include your status generating code here, and return an object
        # of RNagios::Status
      end
    end

    # The name of this plugin (i.e. check_service) follows the Nagios convention of
    # 'check_' as a prefix and a lowercase string for the service it checks
    plugin = MyPlugin.new({:host => 'localhost', :name => 'check_service'})
    status = plugin.check
    $stdout.puts status.message
    exit status.exit_code  # For UNIX/Linux scripts

Of course, there is more to the **Plugin** class than meets the eye with the example above, but for the most part, all plugins you create with RNagios will follow this format.

The `measure` method is where you put your logic to actually check the service or host.  The `measure` method is the only part of the plugin that you must implement.  However, you may want to provide an `initialize` method to setup other variables that are important to your specific needs.  For example, at my place of employment I wrote a Nagios plugin that checks an internal application via an external website.  I needed to handle HTTP connections as well as the cookies that are provided to my plugin as well.  So I added an attribute to my custom plugin called `jar`, and I wrote an `initialize` method that assigns a cookie jar to `jar` using [http-cookie](https://github.com/sparklemotion/http-cookie).  The rest of the **Plugin** parameters are used as is, and only my custom `measure` method requires access to the cookie jar.

Nagios plugins are required to accept command-line parameters in order to customize the service check.  RNagios does not assist in the gathering of command-line parameters.  (We recommend the excellent [trollop](https://rubygems.org/gems/trollop) gem to help with that.)  In any case, Nagios plugins usually need to accept `-H` for the hostname to check along with `-w` and `-c` to indicate warning level and critical level respectively.  Warning levels and critical levels are subjective; only you as the developer can determine if they should be used in your service check or not.  That being said, **Plugin** will measure the time it takes to run its `check` method, and if the status you create is not already set to something like `WARNING` or `CRITICAL`, then **Plugin** will set the status level when the time it takes to run exceeds the limits set by `-w` and/or `-c`.  You can use other command-line parameters as you see fit, and use their values via custom attributes and a custom `initialize` method.

RNagios plugins can be given a **configuration file** to load before the `measure` method is called.  The file must be a **YAML** file, but it does not require any particular syntax.  The configuration file is loaded before `measure` is called so that you can use the information in the `measure` method.  In order to create a Nagios plugin that can check specific hosts and have specific criteria for those checks, it helps to have a configuration file that contains host-specific values.  It also allows you to simplify the configuration of the Nagios server (otherwise the command for your new plugin may need to include significant command-line parameters to check the status of a complex service).