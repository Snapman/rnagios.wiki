To create a functioning Nagios plugin, simply subclass the `Plugin` class, and implement the `measure` method.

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

For the most part, all plugins you create with RNagios will follow this format.

The `measure` method is where you put your logic to actually check the service or host.  The `measure` method is the only part of the plugin that you must implement.  However, you may want to provide an `initialize` method to setup other variables that are important to your specific needs.  For example, at my place of employment I wrote a Nagios plugin that checks an internal application via an external website.  I needed to handle HTTP connections as well as the cookies that are provided to my plugin as well.  So I added an attribute to my custom plugin called `jar`, and I wrote an `initialize` method that assigns a cookie jar to `jar` using [http-cookie](https://github.com/sparklemotion/http-cookie).  The rest of the `Plugin` parameters are used as is, and only my custom `measure` method requires access to the cookie jar.

`status = plugin.check` is where your custom `measure` method will be called.  The rest of the code is intended for a UNIX/Linux check script, because Nagios will expect that such a script will return the correct exit code for UNIX/Linux.  RNagios sets the UNIX/Linux exit code accordingly; you only need concern yourself with explicitly returning it at the end of your script.

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)
- [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)