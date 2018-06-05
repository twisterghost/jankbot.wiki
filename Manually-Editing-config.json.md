Sometimes, especially if you're a developer type, you may want to create or edit the `config.json` file manually.

Here is a template for config.json:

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
that Jankbot should accept admin commands from. These should be strings of the
account ID. For example:

```
// Correct:
  "admins": ["12345", "67890"],

// Incorrect:
  "admins": [12345, 67890],
```

Now we have `"displayName" : "Jankbot",`. This is pretty self explanatory. This
is the name Jankbot will show up as on your friends list.

Finally we come to `"dictionary" : "english.json"`. Jankbot is built for DotA 2
which is highly international. So, Jankbot can learn different languages! You can
specify the dictionary to use on this line. You can use any of the pre-packaged
dictionaries in the `dict/` folder, or you can translate to your own language! If
you do make a translation, please send it our way by a pull request or an email
to michael@jankdota.com so we can include it for others to use as well.