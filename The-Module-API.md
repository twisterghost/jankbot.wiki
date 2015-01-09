Jankbot is designed to be extended by modules. This means anyone can write
extensions for Jankbot using the absurdly simple Jankbot API.

### Square 1

Create a directory for your module and add a `module.json` file that looks like
this:

```javascript
{
  "name": "Module Name",
  "author": "Author Name",
  "main": "module-file.js",
  "license": "MIT",
  "description": "Description of the module"
}
```

Edit `module.json` to your liking. This is the file Jankbot will use to identify
your module when it is loading. After that, just make your module file (with the
same file name as you put in `module.json`) and begin writing your module!

### The API

Your module needs to have at least these three functions exported:

##### exports.handle(input, source)

is the hook into Jankbot's execution system. Jankbot will pass the raw text
and the ID of the user who sent the command to this function (input and source).
This function should parse the user input and decide if your module is capable
of handling the input, and if so, act upon the input. This function should
return `true` if it handles the input, and false (or no return) otherwise.
Returning `true` to Jankbot will stop other modules from checking the input. If
for some reason you want to handle the input but still allow other modules to
execute, simply do your work here and do not return anything.

##### exports.onExit()

runs when Jankbot is shutting down. Useful for ensuring proper saves.

##### exports.getHelp()

returns the help string for your module for when the a user
says 'help' to Jankbot.

#### Core Modules

Jankbot has 3 core modules to give functionality to modules. To use these
modules, simply require them to your file with:

```javascript
var modulename = require('../../core/modulename');
```

Replacing 'modulename' with the module you need.

#### friends.js

The friends.js module gives access to the friends list, messaging and friend
management. It exposes a cornucopia of helpful functions:

##### nameOf(id)

Returns the current known steam name of the given user id.

##### idOf(name [, fuzzy])

Returns the steam ID of the given steam name. Set `fuzzy` to true to use fuzzy
search.

##### set(id, property, value)

Sets an arbitrary property on the user with the given id.

##### get(id, property)

Gets an arbitrary property from the user with the given id. Returns `undefined`
if the property was not found.

##### getAllFriends()

Returns the entire friends list object. Be gentle.

##### getMute(id)

Returns true if the user with the given ID has set Jankbot to mute.

##### setMute(id, mute)

Sets the mute status for the given user to on (true) or off (false).

##### messageUser(id, message)

Messages the user with the given id the given message.

##### broadcast(message, id)

Broadcasts a message to every user except the user with the given ID.

##### forEach(callback)

Runs the given `callback` for each friend, passing in the friend ID:

```JavaScript
friends.forEach(function(friend) {
  friends.set(friend, 'somekey', 'somevalue');
});
```

#### logger.js

The logger.js module is Jankbot's logging system. It should be used over
console.log for bookkeeping purposes.

##### log(message)

Logs the given message.

##### error(message)

Errors with the given message.

#### dota2.js

The good stuff. This module gives access to Dota 2 functionality. This core
module is very new and only has a few built in functions, but exposes `client`,
which is the full Dota2 client. For more info, see
[node-dota2](https://github.com/RJacksonm1/node-dota2)