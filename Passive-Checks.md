**Passive Checks** are checks run by remote servers and then forwarded to the Nagios server via `send_nsca`.  The NSCA daemon on the Nagios server is in charge of collecting these checks and making them available to Nagios.

There are two types of NSCA passive checks: **Host** and **Service**.  **Host** checks are meant for the server or the host of the service or services you are checking.  **Service** checks are for the individual services on that server.

Each type of check has an object associated with it in RNagios: `NscaHostStatus` and `NscaServiceStatus`.  When you get the results from your service check, you create either a `NscaHostStatus` or `NscaServiceStatus`, populate it with the status information, and then `echo` that status to the `send_nsca` program on your remote host.  I don't cover the details of using `send_nsca` here; the short version is that a scheduled job runs on the remote host to send regular checks back to Nagios via `send_nsca`.  The format for these checks is finicky; another reason why this gem exists.

`NscaServiceStatus` is a subclass of `ActiveStatus`, which -- strictly speaking -- does not make sense from an object-oriented point of view (a passive status is a subclass of an active status?).  In practice -- as far as NSCA and Nagios are concerned -- the behavior of a _passive_ service status is exactly the same as an _active_ status, so `NscaServiceStatus` is a subclass of `ActiveStatus`.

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

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)
- [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)