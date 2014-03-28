
Nagios plugins are required to accept command-line parameters in order to customize the service check.  RNagios does not assist in the gathering of command-line parameters.  (We recommend the excellent [trollop](https://rubygems.org/gems/trollop) gem to help with that.)  In any case, Nagios plugins usually need to accept `-H` for the hostname to check along with `-w` and `-c` to indicate warning level and critical level respectively.

Warning levels and critical levels are subjective; only you as the developer can determine if they should be used in your service check or not.  How you accept these level parameters on the command-line is up to you, but `Plugin` will expect the following when constructed:

- :host The host to check
- :w The warning level (numeric)
- :c The critical level (numeric)

Classic Nagios plugins are called on the command-line as follows:

    check_service -H host_to_check -w 15 -c 30

You can use [OptionParser](http://www.ruby-doc.org/stdlib-2.1.1/libdoc/optparse/rdoc/OptionParser.html), the command-line option parser that is built into Ruby, but I recommend using [trollop](https://rubygems.org/gems/trollop) instead.  You just provide an option called `:host` and trollop will accept either `--host` or `-h` by default.  You can tell trollop to use a different default with `:short => '-H'`, hence making it look like a traditional Nagios plugin parameter.  Warning level can be specified as `:warning` (which defaults to `--warning` or `-w`) and critical level can be specified as `:critical` (which defaults to `--critical` or `-c`).  An example follows:

    opts = Trollop::options do
      version "check_service.rb 1.0 (C) Roger A. Rubio"
      banner <<-EOS

    check_service.rb checks the Generic Service.

    Usage: check_service.rb [options]
    where [options] are:
    EOS

      opt :host, "The Generic Service host to connect to", :type => :string, :short => "-H"
      opt :warning, "Warning level (read timeout in seconds)", :default => 4
      opt :critical, "Critical level (read timeout in seconds)", :default => 8
    end

You then call your custom `Plugin` class with those options:

    plugin = GenericServicePlugin.new({ :config_file => "#{File.expand_path File.dirname(__FILE__)}/check_service.yml",
      :host => opts[:host],
      :name => 'check_generic_service',
      :w => opts[:warning],
      :c => opts[:critical],
      :use_ssl => true,
      :verify_ssl => true
      })

    status = plugin.check

`plugin.check` then runs your `measure` method, keeping time and then formatting the output for you.

`Plugin` will measure the time it takes to run its `check` method.  `check` is just a wrapper around `measure`.  If the time it takes to run `check` exceeds the limits set by `-w` and/or `-c`, and the status you return from `measure` is not already set to something like `WARNING` or `CRITICAL`, then `Plugin` will set the status level to the corresponding `WARNING` or `CRITICAL` level, and add check time information to your status message.  Only `:host`, `:w`, and `:c` get special treatment in `Plugin`.  You can use other command-line parameters as you see fit, and `Plugin` will not touch them.

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)
- [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)