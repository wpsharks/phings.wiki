## Phing Examples

In Phing, properties can be set at the command-line using the `-D` option.

```bash
$ phing -D name=value
$ phing -D name1=value1 -D name2='value2'
```

## Special Properties in `websharks/phings`

_**Why Special?** Because these are intended for command-line use only._

### Feature-Related Properties

- **`issue`** Can be used to bypass the prompt for an issue number.

  ```bash
  $ phing feature -D issue=123
  ```

### Release-Related Properties

- **`slack-enable`** Can be used to disable Slack notifications.

  ```bash
  $ phing release -D slack-enable=false
  ```

- **`slack-channel`** Can be used to force Slack notifications into a specific channel. This can be helpful when running tests with the Phing build system; i.e., you can create a private group that only you can see, and send notifications there temporarily.

  ```bash
  $ phing release -D slack-channel='#my-sandbox'
  # Don't forget the hash symbol and don't forget the quotes.
  ```

### Other/Misc. Properties

- ~~**`action`** Not currently exposed by any public targets.~~
- ~~**`type`** Not currently exposed by any public targets.~~

## Overwrite Build Properties

In addition to the special properties listed above, you can also overwrite any property that's normally defined in `.build.props`, using the same `-D` option at the command-line. For a list of all possible build properties, see: [example.props](https://github.com/websharks/phings/blob/master/src/psr4/example.props).

```bash
$ phing build -D project_version=16xxxx
```

## Other Phing Command-Line Options

In addition, Phing itself provides a number of [command-line options](https://www.phing.info/docs/stable/hlhtml/index.html#sec.commandlineargs).