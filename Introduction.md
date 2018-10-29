# Overview

Discordia-Commands is a commands manager designed to make creating commands a lot easier.
This is accomplished by 'injecting' variables into the users code by messing with the environment table. The focus is on ease of programming and customization.

Since Discordia-Commands handles all the chat, this allows users to work on writing commands rather than try to deal with breaking strings for chat messages. However, users can rewrite the handle function if they want to.


# Command Writing

Discordia-Commands allows you to write commands in two different ways. You can load from a file, or you can use the Create method on the command manager.

### Loading from a file

Loading from a file is the preferred method of writing commands. 

By calling LoadCommands on the command manager, you can load commands from an external file.