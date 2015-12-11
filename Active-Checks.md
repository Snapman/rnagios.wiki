When you run a plugin on the Nagios server, you are running an **active check**, and Nagios wants you to format your status in a certain way.  Using RNagios, all you need to do is create an `ActiveStatus` object with the status information from your check.  The logic that actually checks the service is up to you.

### Active Check
    status = ActiveStatus.new
    begin
      # ...
      # Perform service check here
      # ...
      status.status = ActiveStatus::OK
      status.message = 'Server is glowing angelically'
    rescue StandardError => e
      status.status = ActiveStatus::CRITICAL
      status.message = "Server is melting"
    end
    status

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)
- [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)