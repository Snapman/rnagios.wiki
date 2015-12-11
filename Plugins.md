To create a functioning Nagios plugin, simply subclass the `Plugin` class, and implement the `measure` method.  Plugins you create with RNagios should follow this format.

    require 'rnagios'

    class MyPlugin < Plugin
      def measure
        # ...
        # <Perform check here>
        # ...
        # <return RNagios::Status>
      end
    end

    # @host and @name are provided by RNagios as defaults.  It is
    # up to you to provide specific values for these attributes
    plugin = MyPlugin.new({:host => @host, :name => @name})

    # Perform the custom check
    status = plugin.check

    # Print the the message to standard out, where Nagios will be looking for
    # output from this plugin
    $stdout.puts status.message

    # Output the exit code for UNIX/Linux scripts; Windows does not use this code
    exit status.exit_code

The `measure` method is where you put code that actually performs the check.  The `measure` method is the only part of the plugin that you must implement.  However, if you have required attributes that need to be set up before the plugin check is run, you may want to provide an `initialize` method to set them up.  For example, I created a custom Nagios plugin that checks an internal web application via an external website.  The plugin needed to login to a web server and check for expected output.  Since the login process involves cookie handling, I added an attribute to the plugin called `jar`, and the `initialize` method populates `jar` with a cookie jar built by the [http-cookie](https://github.com/sparklemotion/http-cookie) gem.

Nagios doesn't really care what the name of your custom plugin script file is, but the convention is to name it with a prefix of 'check_' and then the lowercase name of the service you are checking.  In this case, the plugin's name would be:

     check_myplugin.rb

Next: [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)

Previous: [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)