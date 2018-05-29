Getting started with the handler is decently easy.

To initialize the command handler, you of course need to require it, but then you need to call it and pass in your discordia client.

`local commands = require('discordia-commands')(client)`

This sets up the handler to start being able to handle commands, initializing it without a client is a no no.

Now the only other thing you absolutely must do to set up the handler is tell it to be ready. 

This can be done one of three ways:

`commands:setReady([bool])`

`commands:setPrefix('!') --Any prefix will do`

`commands:setGuildPrefix('81384788765712384','?') --Guild ID, Prefix`

Once any of these actions are performed, the handler starts reading messages and can start accepting commands.

Although I do recommend setting a prefix.

But wait, we never set up commands? Well, there's a couple of ways to set up commands.

One of which is by loading from a file, this can be done with `commands:loadCommands(filepath)`
This method loads from a file, and injects specific variables into the file to allow for command loading to be easier. 
See the Loading Commands page to see all of the fun part.

The other method is by using `commands:create('name',func,[options])` This is basically the same as loading from a file.

Once commands are added, you can go wild. Good luck. 