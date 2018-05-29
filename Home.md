Discordia-Commands is a commands framework built around the Discordia library.

Designing commands for the framework primarily happens inside of files separate from your bot code, but they can also be built without resorting to different files (Not recommended though)

Discordia-Commands attempts to mask away all of the nitty gritty programming of a command handler and strives to make programming commands a bit easier.

Discordia-Commands uses what I refer to as 'Injection' in which I basically load a bunch of global variables into your code.
This allows for you to gain access to information inside the files that you wouldn't normally be able to, such as the handler itself or your current Discordia client.

