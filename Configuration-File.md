In order to create a Nagios plugin that can check specific hosts and have specific criteria for those checks, it helps to have a configuration file that contains host-specific values.  It also allows you to simplify the configuration of the Nagios server (otherwise the command for your new plugin may need to include significant command-line parameters to check the status of a complex service).

RNagios plugins can be given a **configuration file** to load before the `measure` method is called.  The file must be a **YAML** file, but it does not require any particular structure (other that what **YAML** requires).  Since the configuration file is for your convenience, you can store whatever data you will need for your `measure` method (or you can choose not to use the configuration file at all).  The configuration file is loaded _before_ `measure` is called.

An example of a configuration file is given below:

    myhost:
      url: https://myhost.com/resource
      warning: 15
      critical: 5
      success_content:
      - "<html>"
      - '<title>My Title</title>'
      - '  <body>'
      - '    <p>'
      - '      Test'
      - '    </p>'
      - '  </body>'
      - '</html>'
      ssl_ca_cert_file: myhost.com.crt

This configuration file can be used to store parameters that apply to different hosts.  The `success_content` parameter in this example could be used to test for output that you expect to see.  Again, this example configuration file is not following a required format.  You can use any parameter names and values you require.  The configuration file is for your convenience, and its format is not dictated by **rnagios**.

- [Concepts](https://github.com/Snapman/rnagios/wiki/Concepts)
- [Active Checks](https://github.com/Snapman/rnagios/wiki/Active-Checks)
- [Passive Checks](https://github.com/Snapman/rnagios/wiki/Passive-Checks)
- [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)
- [Configuration File](https://github.com/Snapman/rnagios/wiki/Configuration-File)
- [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)