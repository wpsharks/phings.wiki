## Uploading Distros to AWS

**! NOW ABSOLUTELY REQUIRED TO COMPLETE A RELEASE VIA PHING**

The `$ phing release` command now uploads distros (i.e., `.zip`, `.tar.gz`, and a possible `.phar` file) to AWS S3 and connects them with CloudFront also. This automated upload system is going to be vital at wpsharks.com, where I have been working to develop a directory structure and release process we can use for all of our software moving forward, saving us from needing to do anything via FTP or SSH later. This system will power everything from free version downloads to secret pro URLs that sit behind a proxy. It will also power our release archive for various products at wpsharks.com.

## Requirements

- Install the [AWS CLI Tools](https://aws.amazon.com/cli/) (instructions below).
- Update your `~/.aws/config` and `~/.aws/credentials` file.
- Update your `~/.ws.json` file (aka: `~/.websharks.json`).

Instructions for each of these items follows below...


### Installing AWS CLI Tools

```bash
$ brew install python python3
$ pip install awscli # Easy peesy.
```

### Configuring AWS CLI Tools

**1.** Set the contents of your `~/.aws/config` file to the following:

```txt
[default]
region=us-east-1

[websharks]
region=us-east-1
```

_The `[default]` section is for personal use. The `[websharks]` section is now **absolutely required** when doing a release with our Phing build system, and it must have `region=us-east-1` as seen in the example._


**2.** Set the contents of your `~/.aws/credentials` file to the following:

_Contact @jaswsinc for your AWS keys if you don't already have some that work._

```text
[default]
aws_access_key_id=YOUR PERSONAL KEY HERE
aws_secret_access_key=YOUR PERSONAL SECRET KEY HERE

[websharks]
aws_access_key_id=YOUR WEBSHARKS KEY HERE
aws_secret_access_key=YOUR WEBSHARKS SECRET KEY HERE
```

### Updating `~/.ws.json` (aka: `~/.websharks.json`)

You can pick whichever file name you like better. In this file you should already have several configuration keys from having worked with the WebShark CLI Tools in the past. Note the `cli_tools` key is new (i.e., it changed its name), but what it contains is the same. The `cli_tools` key can also be named `config` (deprecated). While you're in this file, please change the primary `config` key to `cli_tools`. Everything else in the `cli_tools` (aka: `config`) body can remain the same.

**+ Then, please add the new `phings` key as seen below.**

_Get the `phings.aws.salt` value from @jaswsinc via Slack._

```json
{
  "cli_tools": {
    "user": {
      "name": "jaswsinc",
      "projects_dir": "~/projects"
    },
    "github": {
      "username": "jaswsinc",
      "api_key": "xxxxxxxxxxxxxxxxxxxxxx"
    },
    "slack": {
      "username": "jaswsinc",
      "api_key": "xxxxxxxxxxxxxxxxxxxxxx"
    },
    "idonethis": {
      "username": "jaswsinc",
      "api_key": "xxxxxxxxxxxxxxxxxxxxxx"
    },
    "websharks": {
      "username": "jaswsinc",
      "api_key": "xxxxxxxxxxxxxxxxxxxxxx"
    }
  },

  "phings": {
    "aws": {
      "salt": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    }
  }
}
```

## Automating Distro Uploads via Phing

If you've made it this far, you're all set. The good news is there is very little you need to do now. Running `$ phing release` as outlined [in this wiki article](https://github.com/websharks/phings/wiki/GitHub-Releases) will automatically handle AWS uploads for you now. If you have any trouble please let @jaswsinc know.

i.e., Running `$ phing release` a second time to finish a release should end like this for you (see output below). This works for RC releases and also for formal releases too. Care has been taken to structure these files in such a way that it will be extremely difficult to guess their location, even from one release to another in the same project, and yet we still have the ability to do directory scans easily and/or browse an archive using the AWS Console without issue.

Each file that is uploaded to S3 is accompanied by metadata (i.e., headers) that indicates it's version, content disposition headers that force a logical file name when downloading, along with `/latest/` URLs that are designed to always point to the latest release. Also, we have a `/version.txt` file that is publicly queryable so that it's easy to determine the latest version in nearly any programming language from a remote location. In the future, metadata in this archive might be something we want to extend further.

```txt
     [echo] Copied all URLs to clipboard via `pbcopy`. Type: `$ pbpaste` to review.
     [echo] Note: Please keep pro software URLs private. Lite URLs can be shared publicly.
     [echo] These URLs are unique; i.e., they contain version-specific details in their file name.
     [echo]
     [echo] ~ However, '/latest/' distros are simply updated after each release.
     [echo]   i.e., They change only in content. URLs remains the same.
     [echo]
--- REMINDER: Please do NOT share pro software URLs publicly. ---
--- Pro software files must be hidden behind a proxy to conceal their true location. ---

https://github.com/jaswsinc/test-pro/releases/tag/untagged-9383dd900e6b7175a2a9
https://github.com/jaswsinc/test/releases/tag/160530.30144

https://cdn.wpsharks.com/software/releases/test-pro/2b401390e0b9820/v160530.30144.zip
https://cdn.wpsharks.com/software/latest/test-pro/fe68e223733e9a3.zip

https://cdn.wpsharks.com/software/releases/test-pro/2b401390e0b9820/v160530.30144.tar.gz
https://cdn.wpsharks.com/software/latest/test-pro/fe68e223733e9a3.tar.gz

https://cdn.wpsharks.com/software/latest/test-pro/version.txt

https://cdn.wpsharks.com/software/releases/test/80a4d57a883f2e3/v160530.30144.zip
https://cdn.wpsharks.com/software/latest/test/f0241159a251e7d.zip

https://cdn.wpsharks.com/software/releases/test/80a4d57a883f2e3/v160530.30144.tar.gz
https://cdn.wpsharks.com/software/latest/test/f0241159a251e7d.tar.gz

https://cdn.wpsharks.com/software/latest/test/version.txt

BUILD FINISHED

Total time: 2 minutes  40.77 seconds
```

### Breaking Down the Directory Structure

Here's an example using a pro project with the slug `example-pro` and a lite slug of `example`.

- `/software`
  - `/releases`
    - `/example`
      - `/[hash via salt]`
        - `v16xxxx.zip`
        - `v16xxxx.tar.gz`
        - _... for each release by version._
    - `/example-pro`
      - `/[hash via salt]`
        - `v16xxxx.zip`
        - `v16xxxx.tar.gz`
        - _... for each release by version._
  - `/latest`
    - `/example`
      - `[hash via salt].zip` _updated on each formal release_
      - `[hash via salt].zip` _updated on each formal release_
      - `version.txt` _updated on each formal release_
    - `/example-pro`
      - `[hash via salt].zip` _updated on each formal release_
      - `[hash via salt].zip` _updated on each formal release_
      - `version.txt` _updated on each formal release_
    - `/bleeding-edge`
      - `/example`
        - `[hash via salt].zip` _via `$ phing update-bleeding-edge`_
      - `/example-pro`
        - `[hash via salt].zip` _via `$ phing update-bleeding-edge`_

---

## Using `$ phing update-bleeding-edge`

You may have noticed in the directory structure above, there is a folder called `bleeding-edge`.

There is a new command that's designed to assist with testing. It's sort of like doing a very informal release whenever you feel like. It takes all of 5 seconds to run `$ phing update-bleeding-edge` and expose the latest build of the software to others for any feedback.

Here's a typical workflow showing how this can be called upon:

```bash
$ git checkout 000000-dev
$ phing full-build-all
$ phing update-bleeding-edge # Uploads the builds you just generated to AWS.
```

The bleeding edge is only updated when you run `$ phing update-bleeding-edge` explicitly. A project lead can update the bleeding edge as often as they like. It's generally a good idea to run this command after any formal release, but there might be times when a formal release is actually behind the bleeding edge development copy at the time it's released. So the decision is entirely up to the project lead. It's also not required that you use this right now, but I expect it could become more and more useful moving forward.

Why might this be useful? The bleeding edge is being integrated into the WP Sharks Core a little at a time. By exposing a reliable source for the latest development build of the software, any package manager can be configured to install that bleeding edge when put into a debugging mode. This should allow for greater flexibility when testing various plugin combinations moving forward; including some software dependencies, such as the WP Sharks Core itself; e.g., testing s2Member X Pro against the latest WP Sharks Core build way ahead of time, and making it possible for others (not just me) to share in that experience.

So the bleeding edge is a slightly more formal way of stating that you want to test the latest development copy of the software, and the fact that we are keeping this in our archive will make it easier for everyone to depend on it when they setup a local or remote development environment. There might be some ways we could use this in concert with Travis CI also; e.g., in terms of being able to test one software product against another one on the bleeding edge.