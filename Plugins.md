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

Of course, there is more to the `Plugin` class than meets the eye with the example above, but for the most part, all plugins you create with RNagios will follow this format.

The `measure` method is where you put your logic to actually check the service or host.  The `measure` method is the only part of the plugin that you must implement.  However, you may want to provide an `initialize` method to setup other variables that are important to your specific needs.  For example, at my place of employment I wrote a Nagios plugin that checks an internal application via an external website.  I needed to handle HTTP connections as well as the cookies that are provided to my plugin as well.  So I added an attribute to my custom plugin called `jar`, and I wrote an `initialize` method that assigns a cookie jar to `jar` using [http-cookie](https://github.com/sparklemotion/http-cookie).  The rest of the `Plugin` parameters are used as is, and only my custom `measure` method requires access to the cookie jar.

Nagios plugins are required to accept command-line parameters in order to customize the service check.  RNagios does not assist in the gathering of command-line parameters.  (We recommend the excellent [trollop](https://rubygems.org/gems/trollop) gem to help with that.)  In any case, Nagios plugins usually need to accept `-H` for the hostname to check along with `-w` and `-c` to indicate warning level and critical level respectively.  Warning levels and critical levels are subjective; only you as the developer can determine if they should be used in your service check or not.  That being said, `Plugin` will measure the time it takes to run its `check` method.  `check` is just a wrapper around `measure`.  If the time it takes to run `check` exceeds the limits set by `-w` and/or `-c`, and the status you return from `measure` is not already set to something like `WARNING` or `CRITICAL`, then `Plugin` will set the status level to the corresponding `WARNING` or `CRITICAL` level, and add check time information to your status message.  Only `-H`, `-w`, and `-c` get special treatment in `Plugin`.  You can use other command-line parameters as you see fit, and `Plugin` will not touch them.

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)