## Commented Version of Config

```yml
####################################################
#               AutoCommand Config                 #
####################################################

startup:
  # Whether the startup module is enabled.
  enabled: true
  # How long (in seconds) the plugin waits before sending the first command.
  wait-length: 10
  # The interval (in seconds) that the plugin waits between sending commands.
  between-length: 5
  # The list of commands that the plugin executes (In order).
  commands:
    - 'say <MountainT144> Hey, thanks for using my plugin!'
    - 'say Commands can wait between sending!'
```