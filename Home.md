
## toloko

Toloko is a command line tool for translating words. It pretty prints the results in the terminal, and it can also export the results to serialized data formats.

### Table of Contents

-   [Project Status](https://github.com/drawnepicenter/toloko/blob/master/README.md#toloko)
-   [Introduction](https://github.com/drawnepicenter/toloko/blob/master/README.md#introduction)
-   [Platform](https://github.com/drawnepicenter/toloko/blob/master/README.md#platform)
-   [Installation](https://github.com/drawnepicenter/toloko/blob/master/README.md#installation)
    -   [Linux installation](https://github.com/drawnepicenter/toloko/blob/master/README.md#linux-installation)
    -   [Windows installation](https://github.com/drawnepicenter/toloko/blob/master/README.md#windows-installation) 
-   [Usage](https://github.com/drawnepicenter/toloko/blob/master/README.md#usage)
-   [Resources](https://github.com/drawnepicenter/toloko/blob/master/README.md#resources)
-   [Gratitude](https://github.com/drawnepicenter/toloko/blob/master/README.md#gratitude)
-   [Extras](https://github.com/drawnepicenter/toloko/blob/master/README.md#extras)
-   [Completion](#completion)
    -   [Bash instructions](#bash-instructions)
    -   [Zsh instructions](#zsh-instructions)
-   [Configuration](#configuration)
    -   [Examples](#examples)
    -   [Saving flags](#saving-flags)
    -   [Editing](#editing)
-   [Engine](#engine)
-   [Frequently (or Never) Asked Questions](#frequently-or-never-asked-questions)
    -   [What is noon?](#what-is-noon)
-   [Features](#features)
-   [Formats](#formats)
-   [Glosbe](#glosbe)
-   [Hablaa](#hablaa)
-   [New APIs](#new-apis)
-   [Yandex](#yandex)

### Completion

iloa command: **completion**, **comp**

#### Bash instructions

Run `toloko comp >> ~/.bashrc`, then `source ~/.bashrc` to enable shell completion for toloko commands and options.

#### Zsh instructions

To Zsh read your bash script, add to `~/.zshrc`:
`autoload bashcompinit`
`bashcompinit`

Now run `toloko comp >> ~/.zshrc` and `source ~/.zshrc`.

### Configuration

Toloko can get and set values in the configuration file once it's been initialized. Toloko uses the [dotty](https://github.com/deoxxa/dotty) library to allow dot notation for nested values. See the [FAQ](#frequently-or-never-asked-questions) for why I chose [noon](https://github.com/monsterkodi/noon) for the configuration file format.

Toloko command: config

Toloko subcommands:

-   **init**, **i** - Creates configuration file in home directory (~/.iloa.noon)
-   **get**, **g** - Gets a value for a given key. Accepts dot notation for nested values.
-   **set**, **s** - Sets a given key to a given value. Accepts dot notation for nested values.

#### Examples

For globals like `verbose` you can just do `toloko config set verbose true`. For nested properties, use dot notation like so:

```
$ toloko config get glosbe.translate.author
Option glosbe.translate.author is true.

$ toloko config set glosbe.translate.author true
Set option glosbe.translate.author to true.
```

#### Saving flags

By default, the **merge** option is set to _true_, so CLI flags will be merged with the configuration from file. If you pass -s|--save with this, the config file will be overwritten with the current flags. If **merge** is set to _false_, the config file will always be used and --save won't work. To restore all defaults run `toloko config init --force`.

#### Editing

Refer to the [noon](https://github.com/monsterkodi/noon) syntax guide. When editing the configuration file manually, please remember that empty strings are denoted by two pipes: || and 2 or more spaces separate keys from values.

### Engine

-   [chalk](https://github.com/chalk/chalk), [ora](https://github.com/sindresorhus/ora), and [yargonaut](https://github.com/nexdrew/yargonaut) are used to style the terminal output.
-   [moment](https://github.com/moment/moment) manipulates timestamps for rate limiting.
-   [good-guy-http](https://github.com/Schibsted-Tech-Polska/good-guy-http) gets and caches HTTP requests.
-   [yargs](https://github.com/yargs/yargs) is used for creating the CLI.
-   [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) is used for XML format, and [noon](https://github.com/monsterkodi/noon) is used for all other formats.

### Frequently (or Never) Asked Questions

#### What is noon?

[noon](https://github.com/monsterkodi/noon), or 'nother ordinary object notation, is a human-readable data format created by [monsterkodi](https://github.com/monsterkodi). Despite noon being very new, I decided to use it for Leximaven's configuration file because it is incredibly terse, even more so than [hjson](http://hjson.org) and [cson](https://github.com/bevry/cson). This is me supporting a young project that I would like to see get wider recognition. It also makes it dead simple to load and save cson, json, plist, and yaml.

### Features

-   [Extensible](#new-apis)
-   Configuration file in your home directory called `.toloko.noon`
-   Access configuration settings by passing commands, setting flags, or just editing the configuration file manually
-   Sensible command line defaults and aliases
-   XML parsing and building with [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js)
-   [good-guy-http](https://github.com/Schibsted-Tech-Polska/good-guy-http) client with in-memory caching and other neat features. Under the hood is [request](https://github.com/request/request).
-   Save data to [CSON](https://github.com/bevry/cson), JSON, [noon](https://github.com/monsterkodi/noon), Plist, XML, and YAML
-   Translations and examples from [Glosbe](https://glosbe.com)
-   Translations from [Hablaa](http://hablaa.com)
-   Translations and language detection from [Yandex](https://www.yandex.com)

### Formats

Toloko supports the following file formats:

-   [noon](https://github.com/monsterkodi/noon) - Whitespace-sensitive terse data format created by [@monsterkodi](https://github.com/monsterkodi), here used for the configuration and theme systems. See [FAQ](https://github.com/drawnepicenter/toloko/wiki/FAQ).
-   Plain JSON
-   Plain XML
-   [CSON](http://hjson.org/) - JSON for Coffeescript objects
-   [Plist](https://en.wikipedia.org/wiki/Property_list) - OSX/iOS data format
-   [YAML](http://yaml.org/) - Human Readable data format

### Glosbe

From glosbe.com:

Glosbe provides free dictionaries for almost every existing language and [translation memory](https://glosbe.com/tmem/) with over a billion sentences included.

-   Almost every live language.
-   Huge dictionary database.
-   Millions of examples.
-   Unique phrases and expressions.
-   [All Dictionaries](https://glosbe.com/all-dictionaries)
-   [All Languages](https://glosbe.com/all-languages)
-   [Transliteration](https://glosbe.com/transliteration)

Toloko command: **glosbe**, **gl**

Glosbe subcommands:

-   **example**, **ex** - Provides translation examples containing a word
-   **translate**, **trans**, **tr** - Translates a word

### Hablaa

From hablaa.com:

Hablaa provides free translations from and into more than 160 languages.

Toloko command: **hablaa**, **ha**

Hablaa subcommands:

-   **list**, **langs**, **ls** - Lists supported languages
-   **translate**, **trans**, **tr** - Translates a word

### New APIs

Adding new APIs to iloa is pretty straightforward. Look at the docs for [yargs](https://github.com/yargs/yargs) to understand the module format. As an example, here's Hablaa's translate module.

-   [hablaa/translate.js](https://github.com/drawnepicenter/toloko/blob/master/src/commands/hablaa/translate.js)

Each module registers a command with yargs. The command string defines the command and arguments. The builder object defines our options. The handler function contains our command logic.

After configuration checks and theme loading, we assemble the URL from the parsed arguments, `argv`. `good-guy-http` fetches the JSON response. For each piece of data that is printed in the console, the same data is added to the `tofile` object. If `--out` is specified, this object is passed to `tools.outFile` which is then encoded and saved. Finally, if `--save` is specified, options are saved to configuration.

### Yandex

The Yandex.Translate API is a universal text translation tool that uses [machine translation technology](https://yandex.com/company/technologies/translation/) developed at Yandex. It allows developers to integrate machine translation into their applications, services, and sites. Translation is currently available for more than 80 languages.

Developers of small translation projects, which do not exceed 10,000,000 characters a month (and no more than 1,000,000 in 24 hours), can use the Yandex.Translate API for free.

Toloko command: **yandex**, **yx**

Yandex subcommands:

-   **detect**, **dt** - Detects the language being used
-   **list**, **langs**, **ls** - Lists the supported languages
-   **translate**, **tr** - Translates a word
