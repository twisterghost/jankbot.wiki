## Jankbot Installation

**This page has the installation instructions for Jankbot**

You will need:
* NodeJS v0.10.x or higher
* NPM (comes with NodeJS)
* A Steam account with full privilages (and Steam Guard disabled)

Keep in mind that in order to have a fully privilaged Steam account, **you must
make at least one transaction on the account.** If you do not do this, you will
not be able to add the bot to your friends list.

To disable Steam Guard, log into Steam with the account, go to the 'Steam' menu dropdown and choose 'Settings'. Click on the 'Account' tab then click on the 'Manage Steam Guard Account Security' button and disable it.

### Linux/OSX Instructions

1. Download the latest release of Jankbot [here on Github](https://github.com/twisterghost/jankbot/releases).
2. Next, using a terminal, run: `cd /path/to/jankbot/folder` (Be sure to use the path you unzipped it to!)
3. Run `./install` You will see a bunch of text. You may see a lot of warnings. Don't worry about that
stuff. If you get error messages and it stops quickly, you may have an issue with the version of NodeJS you have installed. Be sure it is version 0.10 or higher.
4. Run `./config` and go through the steps.

You can also [Manually create the config file](https://github.com/twisterghost/jankbot/wiki/Manually-Editing-config.json) if you want.

Once everything is set up, you can run jankbot with `./jankbot`.

If you want to use [pm2](https://github.com/Unitech/pm2) to keep Jankbot running, you can use `pm2 start jankbot.js` instead of `./jankbot`. You must have pm2 installed to do this (`npm install -g pm2`, may require admin privileges depending on your OS).

### Windows Instructions

**NOTE:** You may have issues installing the NodeJS packages for Steam on Windows. It is
*recommended* that you use a linux operating system and use NodeJS v0.10.x. See [this page](https://github.com/twisterghost/jankbot/wiki/Windows-Prerequisites) for more info on Windows setup.

Windows installations are unsupported at the moment, but very possible to do. It may just take some installations and tinkering.

Instructions for windows installation are the same as they are for Linux and OSX, except:

* You must install the prerequisites as outlined in the link above
* Run `npm install --production` instead of `./install`
* Run `node scripts/config.js` instead of `./config`
* Run `node jankbot.js` instead of `./jankbot`