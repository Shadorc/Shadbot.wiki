When using `/help command`, the usage section may display something like this:  
`/command <arg1> [<arg2>]`

- `arg1` is displayed between `<>`, it means that this argument is required.
  - You must not write `<` or `>` in your command.
- `arg2` is displayed between `[]`, it means that this argument is optional, you do not need to specify it if it's not necessary.
  - You must not write `[<` or `>]` in your command.

| ***Category*** | ***Name***          | ***Description***                                                                    | ***Example***                                               |
| -------------- | ------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| **Util**       |                     |                                                                                      |                                                             |
|                | weather             | Search [weather](https://openweathermap.org/) report for a city                       | /weather toulon france                                      |
|                | math                | Evaluate an expression                                                               | /math 3\*sin(pi)                                            |
|                | translate           | [Translate](https://translate.google.com) a text                                     | /translate en fr Hello you!                                 |
|                | wikipedia           | Search for [Wikipedia](https://wikipedia.org) article                                | /wikipedia Einstein                                         |
|                | poll                | Create a poll                                                                        | /poll 2m30s "Where do we eat at noon?" "White" "53" "A dog" |
|                | urban               | Search for [Urban Dictionary](https://www.urbandictionary.com/) definition           | /urban Einstein                                             |
|                | lyrics              | Search for music lyrics on [Musixmatch](https://www.musixmatch.com/)                       | /lyrics 21 Guns                                             |
| **Fun**        |                     |                                                                                      |                                                             |
|                | chat                | Chat with an [A.I.](https://www.pandorabots.com/)                                    | /chat Hello you!                                            |
|                | this_day            | Significant events [on this day](https://www.onthisday.com/)                         | /this_day                                                   |
|                | joke                | Random dad [joke](https://icanhazdadjoke.com/)                                       | /joke                                                       |
| **Image**      |                     |                                                                                      |                                                             |
|                | deviantart          | Search random image from [DeviantArt](https://www.deviantart.com/)                   | /image deviantart doom                                            |
|                | wallhaven           | Search random wallpaper from [Wallhaven](https://wallhaven.cc/)                      | /image wallhaven doom                                             |
|                | suicidegirls        | Show random image from [SuicideGirls](https://www.suicidegirls.com/) (**NSFW**)      | /image suicidegirls                                               |
|                | rule34              | Search random image from [Rule34](https://www.rule34.xxx/) (**NSFW**)                | /rule34 doom                                               |
|                | xkcd                | Show random comic from [XKCD](https://xkcd.com/)                                     | /image xkcd latest                                                       |
| **Game**       |                     |                                                                                      |                                                             |
|                | rps                 | Play a Rock–paper–scissors game, win-streak increases gains                          | /game rps rock                                                   |
|                | hangman             | Start or join a Hangman game                                                         | /game hangman hard                                               |
|                | trivia              | Start a Trivia game in which everyone can participate                                | /game trivia                                                     |
|                | russian_roulette    | Play russian roulette                                                                | /game russian_roulette                                           |
|                | slot_machine        | Play slot machine                                                                    | /game slot_machine                                               |
|                | roulette            | Start or join a Roulette game                                                        | /game roulette black 5                                           |
|                | blackjack           | Start or join a Blackjack game                                                       | /game blackjack 100                                              |
|                | dice                | Start or join a Dice game with a common bet                                          | /game dice 5 100                                                 |
|                | lottery             | Buy a ticket for the lottery or display the current lottery status                   | /game lottery 3                                                  |
| **Currency**   |                     |                                                                                      |                                                             |
|                | coins               | Show user's coins                                                                    | /coins @Shadbot                                             |
|                | leaderboard         | Show coins leaderboard for this server                                               | /leaderboard                                                |
|                | transfer            | Transfer coins to a user                                                             | /transfer 100 @Shadbot                                      |
| **Music**      |                     |                                                                                      |                                                             |
|                | play                | Play the music(s) from the url, search terms or playlist                             | /play E1M8                                                  |
|                | pause               | Toggle pause for current music                                                       | /pause                                                      |
|                | stop                | Stop current music                                                                   | /stop                                                       |
|                | skip                | Skip current music and play the next one or directly skip to a music in the playlist | /skip                                                       |
|                | repeat              | Toggle song/playlist repetition                                                      | /repeat playlist                                            |
|                | backward            | Fast backward current music a specified amount of time                               | /backward 1m20                                             |
|                | forward             | Fast forward the current music a specified amount of time                            | /forward 20m1                                              |
|                | volume              | Show or set current volume level"                                                    | /volume 100                                                 |
|                | name                | Current music name                                                                   | /name                                                       |
|                | playlist            | Current playlist                                                                     | /playlist                                                   |
|                | shuffle             | Shuffle current playlist                                                             | /shuffle                                                    |
|                | clear               | Clear current playlist                                                               | /clear                                                      |
|                | bass_boost          | Drop the bass                                                                        | /bass_boost 150                                             |
| **Gamestats**  |                     |                                                                                      |                                                             |
|                | fortnite            | Search for Fortnite statistics                                                       | /gamestats fortnite pc Shadbot                                        |
|                | diablo              | Search for Diablo 3 statistics                                                       | /gamestats diablo eu Shadbot#2230                                     |
|                | csgo                | Search for Counter-Strike: Global Offensive statistics                               | /gamestats cs Shadbot                                                 |
|                | overwatch           | Search for Overwatch statistics                                                      | /gamestats overwatch pc Shadbot#2230                                  |
| **Info**       |                     |                                                                                      |                                                             |
|                | ping                | Test ping                                                                            | /ping                                                       |
|                | info bot            | Show bot info                                                                        | /info bot                                                   |
|                | info user           | Show user info                                                                       | /info user @Shadbot                                         |
|                | info server         | Show server info                                                                     | /info server                                                |
|                | feedback            | Send a feedback                                                                      | /feedback Hey, I can read this!                             |
|                | invite              | Get an invitation for the bot or for the support server                              | /invite                                                     |
|                | achievements        | Show user's [achievements](https://github.com/Shadorc/Shadbot/wiki/Achievements)     | /achievements @Shadbot                                      |
|                | help                | Show the list of available commands                                                  | /help                                                       |
| **Moderation** |                     |                                                                                      |                                                             |
|                | manage_coins        | Manage users coins                                                                   | /moderation manage_coins add 1500 @Shadbot                             |
|                | prune               | Delete messages (include embeds)                                                     | /moderation prune 5                                                    |
|                | kick                | Kick a user                                                                          | /moderation kick @Someone                                              |
|                | softban             | Kick a user and delete his messages from the last 7 days                             | /moderation softban @Someone                                           |
|                | ban                 | Ban a user and delete his messages from the last 7 days                              | /moderation ban @Someone                                               |
|                | iam                 | Create a message with a reaction that gives role(s)                                  | /moderation iam @SomeRole "Click on the emoji to get this role!"       |
|                | rolelist            | Show a list of members with specific role(s)                                         | /moderation role_list @SomeRole                                        |
| **Setting**    |                     |                                                                                      |                                                             |
|                | allowed_roles       | Manage role(s) that can interact with Shadbot                                        |                                                             |
|                | auto_messages       | Manage auto-message(s) on user join/leave                                            |                                                             |
|                | auto_roles          | Manage auto assigned role(s)                                                         |                                                             |
|                | blacklist           | Manage blacklisted command(s)                                                        |                                                             |
|                | language            | Manage default server language                                                       |                                                             |
|                | nsfw                | Manage current channel's NSFW state                                                  |                                                             |
|                | restricted_channels | Restrict commands to specific channels                                               |                                                             |
|                | restricted_roles    | Restrict commands to specific roles                                                  |                                                             |
|                | show                | Show current settings                                                                |                                                             |
|                | default_volume      | Manage music's default volume                                                        |                                                             |