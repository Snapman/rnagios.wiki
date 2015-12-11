In order to create a Nagios plugin that can check specific hosts and have specific criteria for those checks, it helps to have a **configuration file**.  A configuration file simplifies the configuration of the call made to your plugin by the Nagios server (otherwise the command may need to include significant command-line parameters to check the status of a complex service).

RNagios plugins can be given an optional **configuration file** to load before the `measure` method is called.  The file must be a **YAML** file, but it does not require any particular structure (other that what **YAML** requires).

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

This configuration file can be used to store parameters that apply to different hosts.  The `success_content` parameter in this example could be used to test for output that you expect to see.  Again, this example configuration file is not following a required format.  You can use any parameter names and values you require.

Configuration files are provided to the RNagios plugin code by parameter:

    plugin = GenericServicePlugin.new({ :config_file => "#{File.expand_path File.dirname(__FILE__)}/check_service.yml",
      :host => opts[:host],
      :name => 'check_generic_service',
      :use_ssl => true,
      :verify_ssl => true
    })

    status = plugin.check

Command-line parameters are covered in the next section.

Next: [Command-Line Parameters](https://github.com/Snapman/rnagios/wiki/Command-Line-Parameters)

Previous: [Plugins](https://github.com/Snapman/rnagios/wiki/Plugins)