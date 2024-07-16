**Rationale**

If you use an [Overmind](https://github.com/DarthSim/overmind] configuration) to launch Rails server you can configure RubyMine to do the same. 

**Mechanism**

Use the _Run > Edit Configurations_ and add a new configuration based on the Gem Command default.

| Configuration    | Value                   |
| :--------------- |:------------------------|
| Name:            | Local Server            |
| Gem name:        | overmind                |
| Executable name: | overmind                |
| Arguments:       | start -f ./Procfile.all |

Reference: https://www.jetbrains.com/ruby/help/run-debug-configuration-gem-command.html
