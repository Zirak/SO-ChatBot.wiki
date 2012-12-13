You run commands by sending

    !!/commandName [commandArg0, [commandArg1, [...]]]
In a chatroom where the bot is present.

For example:

    !!/listcommands

Will print something like this:

    @yourUsername Available commands: help, listen, live, die, forget, ban, unban, regex, jquery, choose, user, listcommands, define, norris, urban, parse, tell, mdn, get, google, spec, ring, hang, convert, learn, todo, stat, nudge, roll, beautify

The `!!` is how you get the bot's attention. It looks at your message, line by line, and if a line starts with the invocation pattern, the bot reacts to that line. Do note that `!!` is simply the default, but it can be changed - for instance, in the online demo, you don't need to provide a prefix at all.

The `/` signifies "the following is a command". With the `/`, the bot tries to get the command desired, and call it with the given arguments. It then sends the result of the command to the user. If no command matching that name is found, it tries to find command names which look similar. Command-names are case insensitive.

Lacking the `/`, the bot tries to match the message against a series of regular-expressions, specified in `bot.listeners`. If a match is found, it executes the pairing callback, and like a command, relays the result to the user.

You can also provide it with `>`, which forwards it to javascript code evaluation:

    !!> 2 + 2;
    results in
    @yourUsername 4

If no match is found, it prints out a semi-helpful error message: Y U NO MAEK SENSE!?

# The commands

## First, a note on community commands...
Some commands will be annotated as requiring special privileges, so only bot-owners can use them. However, if enough (more than 2) non-privileged users execute "community" or "communal" commands, they will still execute.

Those commands are:
* `/ban`
* `/die`

Now, take a seat and enjoy the show.

## help

    !!/help [cmdName]

When called with no arguments, it returns with a link to this Wiki page.
When called with an argument, a `cmdName`, it displays a help message for the specific commands (or a default message if not help message exists for that command.)

    !!/help
    @awesomesauce [in the making...]

    !!/help spec
    @awesomesauce spec: Find a section in the ES5 spec
    !!/help help
    @awesomesauce No info is available on command help

## eval

    !!/eval javascript-code
Forwards to javascript code eval, as if instead of being called with the command-prefix `/`, it was called with the eval-prefix `>`.

## listen
Forwards the message to the listen API (as if called without the /).

    !!/listen give me a lick
    @Zirak Mmmm! you taste just like raisin
    //is equivalent to
    !!give me a lick

## live

    !!/live

(Special permission needed to use) Resurrects the bot if it's dead.

    assuming the bot is dead:
    @awesomesauce And on this day, you shall paint eggs for a giant bunny.
    oh the things I do with words
    assuming the bot is alive:
    @awesomesauce I'm not dead! Honest!

## die

    !!/die

(Special permission needed to use) Murders the bot. Since it's dead, it can't respond.

## forget

    !!/forget cmdName

Have the bot forget `cmdName`. You may have to have permission to forget certain commands. Once a command is forgotten, it cannot be un-forgotten (unless, of course, it is `/learn`ed.)

    assuming you have permission:
    !!/forget hang
    @awesomesauce Command hang forgotten.
    
    if you do not have permission:
    !!/forget hang
    @awesomesauce You are not authorized to delete the command hang

## ban

    !!/ban [list-of-userids-or-usernames]

(Special permission required to use) Have the bot not respond to any query a specified user sends. Note, that a username will only map to a userid iff that user is in the same room as the bot (error message given if it could not be mapped.)
TODO: make this a real documentation

## unban

    !!/unban [lists-of-userids-or-usernames]

(Special permission required to use) Remove specified user(s) from the banlist. Same username=>userid mapping rules apply as in `/ban` and `/user`

## info

    !!/info [commandName]
Provides some info on the current bot instance or the specified command. Spits out as much information as it has.

    !!/info
    @foobar I awoke on Wed, 12 Dec 2012 20:54:20 GMT (that's about 1 hour ago), and got invoked X times

    assuming foo is a command taught by Dave:
    !!/info foo
    @foobar Command foo, created by Dave, invoked Y times

## regex

    !!/regex text regex [flags]

Prints the result of matching `regex` (a regular exression) against `text`, CSV style.

    !!/regex "I love explosions" "I love (\w+)"
    @awesomesauce I love explosions, explosions
    first part is the whole match ($0), afterwards appear the capturing groups ($1, $2, ...)

## jquery

    !!/jquery arg0 [, arg1[, arg2...]

Give a series of links to the specified jquery properties, after trying to guess what you *really* meant by each one. If it can't guess what you meant, it sends a link to the jquery search page.

For starters, it replaces `$` with `jQuery`.

`jQuery.ajax === ajax`, both produce http://api.jquery.com/jQuery.ajax

`jQuery.fn.animate === animate`, both produce http://api.jquery.com/animate

There is a detailed explanation on the mapping done in the jquery command source code (at the time of writing, it's in `/source/commands.js`, search for `jquery :` or `function jquery`.)

## choose

    !!/choose option0 [, option1 [, option2 [,...]]]

Make the bot choose an option for you.

    !!/choose "go to sleep" "eat food" "do work"
    will result in one of the following, semi-randomly:
    go to sleep
    eat food
    do work

## user

    !!/user [usrid|username=yourUsrid]

Replied directly to the message with a link to the user profile. Defaults to your own userid. The bot tries to map a username to a userid by inspecting the main chatroom it's in. It prints an error message if no pairing is found.

    assuming your usrid is 1337
    !!/user
    :msgid http://stackoverflow.com/users/1337
    which will one-box in SO chat into the user profile

    !!/user 42
    :msgid http://stackoverflow.com/users/42
    assuming he is in the room
    !!/user Esailija
    :msgid http://stackoverflow.com/users/995876

    !!/user tooSexyForThisChat
    @awesomesauce Can't find user tooSexyForThisChat in this chatroom.

## listcommands
Lists the commands. Whoop friggin doop.

## define

    !!/define something

Gives you the definition of `something`. By default, it responds to your message (`:msgid`), not to you the user (`@usrname`). Uses the wonderful [DuckDuckGo api.](http://api.duckduckgo.com/)

    !!/define justice
    :1337 justice: The principle of moral rightness; equity. (source)[http://www.thefreedictionary.com/_/search.aspx?pid=aff18&word=justice)

## norris

    !!/norris

Have a bot tell you a Chuck Norris joke! Uses the [Internet Chuck Norris Database.](http://www.icndb.com/api/)

    one answer might be:
    !!/norris
    @awesomesauce No one has ever pair-programmed with Chuck Norris and lived to tell about it.

## urban

    !!/urban something

Fetches the [urban dictionary](http://urbandictionary.com) definition of `something`.

    !!/urban toast
    @awesomesauce [toast](toast.urbanup.com/256104): Destroyed, terminated, ceased functioning, ended abruptedly by external forces

## parse
Parses the argument according to the bot's mini-macro abilities. Each function (variables are functions taking no arguments) looks like: `$name(argument0, argument1, ...)`; all arguments are optional, but if you pass in invalid stuff, don't expect it to go the extra mile.

TODO: Do a better job. Show examples or shit.

### Macros
Functions defined by the bot.

* `$who` The name of the user who sent the message
* `$someone` The name of a random, recently active user
* `$digit` A random digit between 0-9

* `$encode(string)` Encodes `string` to be fit for use in URIs
* `$rand(min=0, max=100)` Generates a random variable between `min` and `max`. If given only one argument, it is assumed to be `max`.

### Message object content
Objects used by SO when passing messages around.

* `content` Message content
* `event_type` Speaks for itself - will be 1 (new message) or 2 (edited message)
* `id` ?
* `message_id` Number identifying a single message
* `room_id` Room id
* `room_name` Room name
* `time_stamp` Do I have to explain these?
* `user_id` I mean, they're so obvious,
* `user_name` aren't they?

### Extra macros
The command internally accepts more macros (for instance, in `/learn`.) Can't document those in here.

## tell

    !!/tell usrName|msgid cmdName [commandArg0, [commandArg1, [...]]]

Executes the command `cmdName`, and have the output be a reply to either a user or a specific message.

    !!/tell Thor listcommands
    !!/tell 253961 mdn Date.parse

    will output something like this:
    @Thor Available commands: help, listen, live, die, forget, ban, unban, regex, jquery, choose, user, listcommands, define, norris, urban, parse, tell, mdn, get, google, spec, ring, hang, convert, learn, todo, stat, nudge, roll, beautify
    :253961 https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Date/parse

**NOTE:** For bot-safety reasons, there are several commands which cannot be executed via `tell`. At the time of writing, they are `tell` and `forget`.

## mdn
Fetches an [mdn](https://developer.mozilla.org/en-US/) link.

    !!/mdn search
    @Zirak [search - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Global_Objects/String/search)

## get

    !!/get getterName [range [userid]]

    or, to be more descriptive:
    !!/get answer|question [first|last [userid]]

    The following provide the same result, assuming your userid is 1337:
    !!/get answer
    !!/get answer last 1337
    !!/get answer 1337
    Which is a link to the latest answer by user 1337, at the time of writing:
    :msgid http://stackoverflow.com/questions/9360564/is-there-a-good-cpan-module-to-implement-state-machines-when-parsing-text/9364073#9364073

#### getterName
Name of what you wish to get. Valid values are `answer` and `question`.

#### range
The "range" specifier of what you wish to get. Valid values: `first`, `last` and `between`.

If `between` is specified, then the next two arguments should be the beginning date, and the end date, as such:

    !!/get getterName between "beginning date" "end date" [userid]

Both dates are supposed to be valid strings, which can be parsed by `Date.parse`

#### userid
The userid of the user from which you wish to get. Defaults to your own.

## learn

    !!/learn commandName outputPattern [inputRegex [description]
    !!/learn greet "Hello, $0!" \w+
    !!/learn greet 'Hello, $0!' \w+ 'summons the lord'

#### commandName
An alphanumeric, dash - and underscore _ string, self explanatory

### outputPattern
A string passed to `/parse` (see above for doc), with the matched groups (`$0, $1, ...` for the capture-groups in `inputRegex`) as the extra variables.

### inputRegex
A regular expression, which will be matched against the command arguments.

Defaults to `.*`

### description
Optional. Additional info displayed when the command is `/help`ed.

## hang

    !!/hang [guess]

Starts a Hangman game. If there is no game running, calling this command in any form will start a new game. If a game is running, then it accepts a single argument as your guess. Error messages included.
You have 6 guesses before you lose.

## todo

    !!/todo get|add|rm item0|[count [, item1 [...]]]

A personal todo list.

### get

    !!/todo get [count]

	Grab the first two items:
	!!/todo get 2
	Grab all the items:
	!!/todo get

### add

	!!/todo add item0 [, item1 [,...]]

	Add an item to your todo list:
	!!/todo add eat
	Make sure to wrap values with spaces in quotes:
	!!/todo add "eat apple"

	Insert several items at once:
	!!/todo add "eat apple" "go to bathroom" floss

### rm

    !!/todo rm index0 [, index1 [,...]]
    (index is 0-based)

    Remove the 1st item:
    !!/todo rm 0

    Remove the 3rd and 4th:
    !!/todo rm 2 3

## roll

    !!/roll DnD-roll-notation

Rolls dice based on the DnD dice-roll notation:

    MdN = roll M N-sided dice

You can apply arithmetic operators `+-*/` to rolls as well:

    MdN + X
    MdN / X

And so on.
`X` can either be a number, or another roll:

    MdN - YdX
    MdN * YdX

etc. The `d` operator has the highest precedence of all operators, followed (of course) by `*/` and then `+-`.

    !!/roll 1d6
    @awesomesauce 5 => 5
    first comes a CSV list of rolls, then a =>, and then the overall total

    !!/roll 1+1*0
    @awesomesauce => 1
    !!/roll 1/2d8-8
    @awesomesauce 5,8 => -7.923076923076923
    since d has the highest precedence, 2d8 is rolled and then summed first:
      1/13-8
      0.07692307692307693-8
      -7.923076923076923

**NOTE:** Some limitations

    the d operator is not chainable
    !!/roll 1d6d8
    :1337 Could not process input. Error: Unexpected unchainable operator d on column 3
    of course, these so-called regular people would think column 3 is a 6, but you start counting from 0, right?

    the LHS of d, the roll-count, cannot exceed 100
    !!/roll 1337d1
    :1337 Could not process input. Error: Maximum roll count is 100

    division by zero is impossibru
    !!/roll 1/0
    :1337 Could not process input. Error: Division by 0

## spec

    !!/spec something

Searches the [informal ES5 spec](http://es5.github.com/) section titles for `something`.

    !!/spec null
    @awesomesauce [4.3.11 null value](http://es5.github.com/#x4.3.11), [4.3.12 Null type](http://es5.github.com/#x4.3.12), [7.8.1 Null Literals](http://es5.github.com/#x7.8.1), [8.2 The Null Type](http://es5.github.com/#x8.2)

    !!/spec monkey
    @awesomesauce monkey could not be found in spec

Created as a way to use `/tell` with listeners.

## stat

    !!/stat [usrid=yourOwnUsrid] [extended]
    !!/stat
    [Amaan Cheval](http://stackoverflow.com/users/401137/amaan-cheval) has 4542 reputation, earned 0 rep today, asked 8 questions, gave 203 answers, for a q:a ratio of 8:203.
    !!/stat 401137 extended
    [Amaan Cheval](http://stackoverflow.com/users/401137/amaan-cheval) has 4542 reputation, earned 0 rep today, asked 8 questions, gave 203 answers, for a q:a ratio of 8:203.
    avg. rep/post: 21.526066350710902, 2 gold badges, 10 silver badges and 27 bronze badges.

Gives useless stats about a user. Omit first argument to get your own, pass a 2nd argument `extended` (must be that word) for extended stats. Doing `/stat extended` will look for a user called `extended`, so if you pass that, include an identifier.

## convert

    !!/convert [number][unit]
Converts a unit of measurement to its counterparts (e.g. degrees to radians.) Units are case-sensitive (e.g. `F` is Farrenheit, `f` is feet, and `c` does not map to `C` (Celsius).)

    !!/convert list
Displays a list of known units. Just the units. No explanations. If you don't know what the units mean, you probably don't need them, or you can experiment and see.

    !!/convert 100C
    @Zirak 212F, 373.15K
    !!/convert 100m
    @Zirak 328.0839f
    !!/convert list
    @Zirak C, F, K, m, f, km, mm, i, d, r, g, lb

## nudge

    !!/nudge interval message
    !!nudge interval message
(apologies in advance if I write `nudge` as `nude`) Registers the bot to send you `message` after `interval` minutes. This is a very amnesic feature, as it forgets all nudges registered when the refreshes. Yes, I know, it sucks, needs to be fixed or some shit.

Alternative listener syntax:

    !!nudge|remind|poke me? in? interval message

## ring
TODO, possibly remove command since it's useless

## beautify

    !!/beautify msgid [language=js]
Beautifies the message corresponding to `msgid`, according to the language.

    !!/beautify usrname [language=js]
Grabs the user's last message and work with that.

This command works with the DOM, so the bot owner's main window is the only one accessible. Furthermore, it doesn't work on arbitrary messages, but on messages available in the DOM. Will most likely be unavailable when (if) the bot moves to the server.

## google

    !!/google query
Returns the first 3 results of googling `query`. Note that the query is passed verbatim, so you can go wild on query modifiers (like `site:`, `inurl:`, quoting, etc.)

I'm not very good at writing documentation.