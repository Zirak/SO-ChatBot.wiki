Listeners are commands only with "looser" syntax; i.e. they are matched against regular expressions. Listeners are invoked by simply omitting the `/` command prefix:

    !!give me a lick

Where the `!!` is the Invocation Pattern (see [main](Interacting-with-the-bot), subject to change by bot handler. In this wiki, `!!` is assumed). The general form being:

    !!text

Easy, right?

Okay, let's move on to listing

# The Listeners #
This wiki assumes (for demonstration purposes) that your username is Dave, your user-id is 5318008 and the message you sent has an id of 42.

* [help](#help)
* [laws](#laws)
* [lick](#lick)
* [define](#define)
* [personality](#personality)
* [cowsay](#cowsay)
* [firefly](#firefly)
* [weasel](#weasel)
  * [choose](#weasel-choose)
  * [question](#weasel-question)

<a name='help' />
## help

    regexp: /^help(?: (\S+))?/
    !!help [command]

Fetches documentation for given command, or general help article. Synonym of [`/help [command]`](Commands#help)

<a name='laws' />
## laws

    regexp: /^tell (me (your|the) )?(rule|law)s/
    !!tell me your laws

Prints out the laws which the bot must follow.

<a name='lick' />
## lick

    regexp: /^give (.+?) a lick/
    !!give target a lick

Licks `target`. I have a feeling `target` will taste like grapes.

<a name='define' />
## define

    regexp: /^what(?:'s|'re)?\s(?:(?:is|are)\s)?(?:(?:an|a)\s)?([\w\s\-]+)\??/
    !!what's a subject?
    regexp: /^define\s(?:(?:an|a)\s)?([\w\s\-]+)/
    !!define subject

Synonym for [`/define subject`](Commands#define).

<a name='personality' />
## personality
These are Easter-egg-ish. Use with caution and discretion.

    regexp: /thank(s| you)/
    regexp: /sorry/
    regexp: /bitch/

<a name='cowsay' />
## cowsay

    regexp: /cow(think|say)\s(?:([eT])=(.{0,2})\s)?(?:([eT])=(.{0,2})\s)?(.+)/
    !!cowsay moooo

An implementation of [cowsay](http://en.wikipedia.org/wiki/Cowsay). Available arguments are `e=xx` and `T=xx` for eyes and tongue respectively. Cowthink is also included and accepts the same arguments..

    !!cowthink mooo
    !!cowsay e=@@ T=UU
    !!cowthink mooo?

<a name='firefly' />
## firefly

    regexp: /(which |what |give me a )?firefly( episode)?/i
    !!give me a firefly

Gives you a Firefly episode to watch. If you did not explicitly tell it to give you an episode, you may also get the movie.

    !!which firefly episode
    @Dave Episode 11 - Trash
    !!which firefly
    @Dave Serenity (movie)

<a href='nudge' />
## nudge

    regexp: /(?:nudge|remind|poke)\s(?:me\s)?(?:in\s)?(\d+m?)\s?(.*)$/
    !!nudge in 20 get the pizza out

Synonym for [`/nudge interval message`](Commands#nudge).

<a href='substitution' />
## substitution

    regexp: /^\s*s(\/|\|)((?:(?:\\\1)|[^\1])*?)\1((?:(?:\\\1)|[^\1])*?)\1(g?i?)/
    !!s/pattern/replacement/flags

Performs a substitution on a message matching `pattern`. The replacement is done with [`replacement.replace`](https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Global_Objects/String/replace#Specifying_a_string_as_a_parameter). In case the world burns and mdn goes down, here are the special patterns you can use in `replacement` (to grab stuff from the capture):

| Pattern | Meaning                                     |
|---------|---------------------------------------------|
| $`n`    | The `n`th capturing group ($1, $2, $3, ...) |
| $&      | The entire match                            |
| $\`     | The substring preceding the match           |
| $'      | The substring following the match           |
| $$      | A literal dollar sign                       |

    foo is the bar
    !! s/foo(.*)bar/blorg$1blarg/
    @Dave blorg is the blarg

    my panties are on fire
    !! s/.+/$& and they smell like toast/
    @Dave my panties are on fire and they smell like toast

**Note**: This listener works on the DOM of the bot's window. That means that it'll only work on messages which are on the same main window as the bot's.

<a name='weasel' />
## winded weasel
An old, jaded weasel which helps you make life decisions.

<a name='weasel-choose' />
### choosing

    regexp: /^\s*(choose|should)?.*\sor\s[^$]/i
    !!a or b or c

Beckon the weasel choose an option for you. Options are delimited by the word `or`. Surprise.

    !!should I stay or should I go?
    @Dave You should stay

<a name='weasel-question' />
### questions

    regexp: /\b(am|are|can|could|do|does|is|may|might|shall|should|will|would)\b/i
    !!does this dress make me look fat?

Ask the weasel to enlighten your question with a (sort-of) yes/no answer.

    !!will I die tomorrow?
    @Dave All signs point to yes.