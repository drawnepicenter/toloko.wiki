Adding new APIs to iloa is pretty straightforward. Look at the docs for [yargs](https://github.com/yargs/yargs) to understand the module format. As an example, here's Hablaa's translate module.

- [hablaa/tr.js](https://github.com/drawnepicenter/toloko/blob/master/src/cmds/hablaa/tr.js)

Each module registers a command with yargs. The command string defines the command and arguments. The builder object defines our options. The handler function contains our command logic.

After configuration checks and theme loading, we assemble the URL from the parsed arguments, `argv`. `good-guy-http` fetches the JSON response. For each piece of data that is printed in the console, the same data is added to the `tofile` object. If `--out` is specified, this object is passed to `tools.outFile` which is then encoded and saved. Finally, if `--save` is specified, options are saved to configuration.
