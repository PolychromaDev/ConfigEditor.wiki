# Commands
Here you will find a list of commands as well as how to use them.
An argument in `<>` is required while one in `[]` is optional. For all commands `plugin name` supports tab completion.
Currently the only permission for commands is `config.edit`. This gives permission to use all of the commands.

## /config load \<plugin name\> [file name]
This command loads the config file for a specific plugin. Plugin name should be the name of the plugin you want to edit the config of. If file name is specified then it will look for a file with that name rather than "config.yml".

To run any other command, the config must first be loaded with the `/config load` command. Only one config can be loaded per plugin at a time. Loading a new config for a plugin that already has one loaded will overwrite any unsaved changes you made.

## /config read \<plugin name\> \<key\>
This command reads one line from the config. Key is the name of the config variable you want to read. Key supports tab completion.

## /config set \<plugin name\> \<key\> \<value\>
This command sets the value of a line in the config. Key is the name of the config variable you want to read. Key supports tab completion. Value is what you want to set it to.

## /config save \<plugin name\>
This command saves the config to the file. Typically, plugins will need to be reloaded before the config changes will be applied. If possible try to use the plugins reload command rather than the `/reload` command, as it can sometimes break certain plugins. If you a plugin such as PlugMan you can use that to reload an individual plugin rather than all of them.

## /config print \<plugin name\> [page number]
This command prints out a section of the config. If page number is given, it will show that page rather than the first one.
