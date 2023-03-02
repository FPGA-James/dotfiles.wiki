# PLUGINS

The init.lua will pull in any plugins that require configuration

The configuration files are located in lua/$USER/plugins:
- Some files  have their own dedicated folder, this allows for more detailed config if required
- The rest of the files have a single file lua file, *plugin-name*.lua

## Note:
Not all plugins are used by NeoVIm, so you might see some overlapping in functionality between plugins.
the top level *init.lua* determines what plugins will be loaded.

## Loaded Plugins
The following Plugins are used:
- [Alpha-nvim](https://github.com/goolord/alpha-nvim)
