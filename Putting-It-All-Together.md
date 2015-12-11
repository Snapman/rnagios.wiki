Here is a skeleton of a complete Nagios plugin built with RNagios and the [trollop](https://rubygems.org/gems/trollop) gem.  Just fill in the blanks with the code you need to check your host or service.

This code is one monolithic piece of code to illustrate how to make a quick Nagios plugin.  You can break out the class definition and command-line portion into separate files if you so desire.

    #!/usr/bin/env ruby

    require 'rnagios'
    require 'trollop'
    require 'yaml'

    class HostCheckPlugin < Plugin

      def initialize(params={})
        super(params)
        # ...
        # Handle initialization parameters here
        # ...
      end

      def measure
        begin
          status = ActiveStatus.new
          error = nil

          # ...
          # Perform host/service check here
          # Set "error" to appropriate value
          # ...

          if error.nil?
            status.status = ActiveStatus::OK
            status.message = 'Host is UP'
          elsif error.include?('WARN')
            status.status = ActiveStatus::WARNING
            status.message = 'Host has WARNING status'
          else
            status.status = ActiveStatus::CRITICAL
            status.message = 'Host is DOWN'
          end
        rescue StandardError => e
          status.status = ActiveStatus::CRITICAL
          status.message = 'Error occurred while trying to check host'
        end

        status
      end # End of measure

    end # End of HostCheckPlugin

    opts = Trollop::options do
      version "check_host_check.rb 1.0"
      banner <<-EOS

    check_host_check.rb checks to see if the host is up or down.

    Usage: check_host_check.rb [options]
    where [options] are:
    EOS

      opt :host, "The host to check", :type => :string, :short => "-H"
      opt :warning, "Warning level", :default => 30
      opt :critical, "Critical level", :default => 60
    end

    plugin = HostCheckPlugin.new({
      :config_file => "#{File.expand_path File.dirname(__FILE__)}/check_host_check.yml",
      :host => opts[:host],
      :name => 'check_host_check',
      :w => opts[:warning],
      :c => opts[:critical],
      :use_ssl => true,
      :verify_ssl => true
    })

    status = plugin.check
    $stdout.puts status.message
    exit status.exit_code

Previous: [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)