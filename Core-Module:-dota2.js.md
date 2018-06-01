```javascript
const dota2 = require('../../core/dota2.js');

dota2.launch();
```

The good stuff. This module gives access to Dota 2 functionality. This core module is very new and only has a few built in functions, but exposes a node-dota2 client with `dota2.getClient()`, For more info, see [node-dota2](https://github.com/RJacksonm1/node-dota2).

##### `dota2.launch()`

Launches Dota for Jankbot. Always use this function to ensure Dota is launched instead of the direct `dota2.client.launch()`, as this function will not try to relaunch if Jankbot is already in-game.

##### `dota2.gg()`

Quits Dota for Jankbot. Always use this function instead of the direct `dota2.client.exit()`, as this function will not try to quit if Jankbot is already out of the game.

##### `dota2.getClient()`

An instance of `node-dota2@6.0.1`. You can see a full list of functionality by reading the [node-dota2 readme](https://github.com/RJacksonm1/node-dota2)