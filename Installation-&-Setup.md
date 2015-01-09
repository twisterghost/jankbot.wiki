## Jankbot Installation

**This page has the installation instructions for Jankbot**

You will need:
* NodeJS v0.10.x or higher
* NPM (comes with NodeJS)
* A Steam account with full privilages (and Steam Guard disabled)

Keep in mind that in order to have a fully privilaged Steam account, **you must
make at least one transaction on the account.** If you do not do this, you will
not be able to add the bot to your friends list.

**To begin**, download the latest release of Jankbot
[here on Github](https://github.com/twisterghost/jankbot/releases).

Next, using a terminal, run:

`cd /path/to/jankbot/folder` (Be sure to use the path you unzipped it to!)

Then, run `npm install`

You will see a bunch of text. If you aren't a programmer, don't worry about that
stuff.

**NOTE:** You may have issues installing the NodeJS packages for Steam. It is
*recommended* that you use a linux operating system and use NodeJS v0.10.x

Once the packages are installed, you will need to set up the config file.

**Option 1: Run `node config` and go through the steps.**

**Option 2: Follow the instructions below to do it manually**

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
credientials of the steam account you want Jankbot to use.

The next part is `"admins" : [],`. This is a list of the administator accounts
that Jankbot should accept admin commands from.

Now we have `"displayName" : "Jankbot",`. This is pretty self explanatory. This
is the name Jankbot will show up as on your friends list.

Finally we come to `"dictionary" : "english.json"`. Jankbot is built for DotA 2
which is highly international. So, Jankbot can learn different languages!
Unfortunately, JankDota's developers aren't fluent in much else besides English
and idiocy, so we only have an English dictionary out of the box. **HINT HINT
if any multilingual people out there want to translate and make some
dictionaries we would love you forever!**

Anyway, to use a different dictionary file, change that value to point to the
dictionary you'd like to use.