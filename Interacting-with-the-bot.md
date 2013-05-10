You run commands by sending

    !!/commandName [commandArg0, [commandArg1, [...]]]
In a chatroom where the bot is present.

For example:

    !!/listcommands

Will print something like this:

    @yourUsername help, listen, eval, live, die, refresh, forget, ban, unban, info, jquery, choose, user, listcommands, purgecommands, define, norris, urban, parse, tell, mdn, beautify, convert, get, github-status, google, hang, learn, nudge, spec, stat, todo, undo

The `!!` is how you get the bot's attention. It looks at your message, line by line, and if a line starts with the invocation pattern, the bot reacts to that line. Do note that `!!` is simply the default, but it can be changed - for instance, in the online demo, you don't need to provide a prefix at all.

The `/` signifies "the following is a command". With the `/`, the bot tries to get the command desired, and call it with the given arguments. It then sends the result of the command to the user. If no command matching that name is found, it tries to find command names which look similar. Command-names are case insensitive.

Lacking the `/`, the bot tries to match the message against a series of regular-expressions, specified in `bot.listeners`. If a match is found, it executes the pairing callback, and like a command, relays the result to the user.

You can also provide it with `>`, which forwards it to javascript code evaluation:

    !!> 2 + 2;
    results in
    @yourUsername 4

If no match is found, it prints out a semi-helpful error message: Y U NO MAEK SENSE!?

### Commands
The wiki for commands can be found [here](Commands).

### Listeners
And the wiki for listeners can be found [here](Listeners).

I'm not very good at writing documentation.