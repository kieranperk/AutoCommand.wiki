## Commented Version of Config

```yml
####################################################
#               AutoCommand Config                 #
####################################################

startup:
  # Whether the startup module is enabled.
  enabled: true
  # How long (in seconds) the plugin waits before sending the first command.
  wait-length: 5
  # The interval (in seconds) that the plugin waits between sending commands.
  command-interval: 2
  # The list of commands that the plugin executes (In order).
  commands:
    - "say [AutoCommand] Thanks for using me!"
    - "say [AutoCommand] You can set a custom interval between sending commands."
    - "say [AutoCommand] And you can add an UNLIMITED AMOUNT OF COMMANDS!"
    - ""
    - "say [AutoCommand] You can also send blank commands which don't execute anything."
```