## GitHub Feature Branches

- `$ phing feature-start` (alias: `$ phing feature`) Can be used to start a new feature branch following the WebSharks Hubflow model. Must start from the `000000-dev` branch when running this command. By default, this command will also open a PR at GitHub for you. If you prefer not to do that, you can do: `$ phing feature-start -D pr=false`. Also, by default, it will prompt you for an issue number to associate with the feature branch. If you'd like to bypass that prompt, do: `$ phing feature-start -D issue=123`, where `123` is the issue number passed via the command-line instead of through a prompt.

- `$ phing feature-finish` Can be used to finish a feature branch following the WebSharks Hubflow model. You must be on an existing feature branch when calling this command. The current feature branch will be deleted if all qualifying factors allow it, and you'll be moved back to the dev branch, with all latest changes merged in. Feedback is provided at the command line should there be a problem.

---

## Requirements

- You need to have Git and you need to have the [Hub](https://github.com/github/hub) tool installed already.