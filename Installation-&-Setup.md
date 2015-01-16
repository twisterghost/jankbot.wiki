## Jankbot Installation

**This page has the installation instructions for Jankbot**

You will need:
* NodeJS v0.10.x or higher
* NPM (comes with NodeJS)
* A Steam account with full privilages (and Steam Guard disabled)

Keep in mind that in order to have a fully privilaged Steam account, **you must
make at least one transaction on the account.** If you do not do this, you will
not be able to add the bot to your friends list.

### Linux/OSX Instructions

* download the latest release of Jankbot [here on Github](https://github.com/twisterghost/jankbot/releases).
* Next, using a terminal, run: `cd /path/to/jankbot/folder` (Be sure to use the path you unzipped it to!)
* Run `./install` You will see a bunch of text. You may see a lot of warnings. Don't worry about that
stuff. If you get error messages and it stops quickly, you may have an issue with the version of NodeJS you have installed. Be sure it is version 0.10 or higher.

Once the packages are installed, you will need to set up the config file.

* Option 1: Run `./config` and go through the steps.
* Option 2: Follow the instructions below to do it manually

Create a file called `config.json` and use this template:

```javascript
{
  "username": "your_bot_account_username",
  "password": "your_bot_account_password",
  "admins" : [],
  "displayName" : "Jankbot",
  "dictionary"  : "english.json"
}

```

Let's run through this quickly. This file is loaded into Jankbot and configures
him to run to your specifications. Set the username and password to match the
credentials of the steam account you want Jankbot to use.

The next part is `"admins" : [],`. This is a list of the administrator accounts
that Jankbot should accept admin commands from.

Now we have `"displayName" : "Jankbot",`. This is pretty self explanatory. This
is the name Jankbot will show up as on your friends list.

Finally we come to `"dictionary" : "english.json"`. Jankbot is built for DotA 2
which is highly international. So, Jankbot can learn different languages! You can
specify the dictionary to use on this line. You can use any of the pre-packaged
dictionaries in the `dict/` folder, or you can translate to your own language! If
you do make a translation, please send it our way by a pull request or an email
to michael@jankdota.com so we can include it for others to use as well.

Once everything is set up, you can run jankbot with `./jankbot`.

### Windows Instructions

**NOTE:** You may have issues installing the NodeJS packages for Steam on Windows. It is
*recommended* that you use a linux operating system and use NodeJS v0.10.x. See [this page](https://github.com/twisterghost/jankbot/wiki/Windows-Prerequisites) for more info on Windows setup.

Instructions for windows installation are the same as they are for Linux and OSX, except:

* You must install the prerequisites as outlined in the link above
* Run `npm install --production` instead of `./install`
* Run `node scripts/config.js` instead of `./config`
* Run `node jankbot.js` instead of `./jankbot`