Windows is unsupported for installation, but running Jankbot on windows is very possible. The issue lies within the lack of OpenSSL pre-installation on windows. One of Jankbot's major dependencies, `node-steam`, relies on a NodeJS package called `ursa` (funnily enough).

Luckily, ursa has a section on how to install the things needed for it to work on windows.

**If you are trying to get Jankbot to work on windows and you are having issues, please read [this section](https://github.com/NodePrime/ursa#testing) of the README on the ursa repository.**