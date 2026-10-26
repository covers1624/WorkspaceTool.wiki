## Overview
Run configurations are configured under the `workspace` block. See [[Getting Started]] for an overview.

Syntax:
```yml
runs:
  - name: 'Group/Your run name here'    # The name of the run configuration.
    template: 'template name here'      # A template, used and included by other runs. May not be set along side `name`
    config:                             # An abitrary map of values, used to declare various Framework features.
      some_key: some_value 
    from:                               # Inherit properties from another template here.
      - 'some other template here'
    run_dir: './run'                    # The working directory, relative to the workspace root.
    main_class: 'com.example.MainClass' # The main class to start.
    args:                               # Any command line arguments
      - 'some'
      - 'args'
    vm_args:                            # JVM arguments
      - '-Xmx4g'
      - '-Xms2g'
    sys_props:                          # Any system properties
      some_system_prop: 'and its value'
    env:                                # Any environment variables
      MY_ENV_VAR: 'with a value'
```

## Properties
`name` - `String` Declare this run configuration is to be shown in the IDE with the given name. May be prefixed with a group, `DataGen/MyMod` for example. This will show up as a folder in Intellij. You may not nest folders due to Intellij limitations.

`template` - `String` Declare this run configuration is a template, it can only be used by other run configs. Incompatible with `name`.

`config` - `Map<String, String>` A free form key-value pair for various uses. Used to enable different extension behaviour.

`from` - `List<String>` Any templates to extend from. Each template is applied in-order, _before_ this configuration. Your configuration can always override entries. `args` and `vm_args` are joined together.

`run_dir` - `String` The working directory for the run configuration. Relative to the workspace root.

`main_class` - `String` The main class to start.

`args` - `List<String>` Any additional CLI argument to supply.

`vm_args` - `List<String` Any additional JVM arguments to supply.

`sys_props` - `Map<String, String>` Any Java System Properties to supply.

`env` - `Map<String, String>` Any environment variables to spply.

## Dev Login
[DevLogin](https://github.com/covers1624/DevLogin) is supported via the `dev_login` config property, the value specified is the profile to use.
```yml
config:
  dev_login: 'default'
```

## NeoForge
The neoforge run target may be specified via the `type` config property, with the value of `client`, `server` or `data`.
```yml
config:
  type: 'client' # or 'server' or 'data'
```