Toloko can get and set values in the configuration file once it's been initialized. Toloko uses the [dotty](https://github.com/deoxxa/dotty) library to allow dot notation for nested values.

Toloko command: config

Toloko subcommands:

- **init** - Creates configuration file in home directory (~/.toloko.noon)
- **get** - Gets a value for a given key. Accepts dot notation for nested values.
- **set** - Sets a given key to a given value. Accepts dot notation for nested values.

#### Examples

For globals like `verbose` you can just do `toloko config set verbose true`. For nested properties, use dot notation like so:

    $ toloko config get glosbe.translate.author
    Option glosbe.translate.author is true.

    $ toloko config set glosbe.translate.author true
    Set option glosbe.translate.author to true.

#### Saving flags

By default, the **merge** option is set to *true*, so CLI flags will be merged with the configuration from file. If you pass -s|--save with this, the config file will be overwritten with the current flags. If **merge** is set to *false*, the config file will always be used and --save won't work. To restore all defaults run `toloko config init --force`.

#### Editing

Refer to the [noon](https://github.com/monsterkodi/noon) syntax guide. When editing the configuration file manually, please remember that empty strings are denoted by two pipes: || and 2 or more spaces separate keys from values.
