When using `/help command`, the usage section may display something like this:  
`/command <arg1> [<arg2>]`

- `arg1` is displayed between `<>`, it means that this argument is mandatory.
  - You must not write `<` or `>` in your command.
- `arg2` is displayed between `[]`, it means that this argument is optional, you do not need to specify it if it's not necessary.
  - You must not write `[` or `]` in your command.

| _**Category**_ | _**Name**_       | _**Description**_                                                              | _**Example**_                                               |
| -------------- | ---------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| **Utils**      |                  |                                                                                |                                                             |
|                | weather          | Show [weather](https://openweathermap.org/) broadcast                          | /weather toulon,france                                      |
|                | calc             | Evaluate an expression                                                         | /calc 3\*sin(pi)                                            |
|                | translate        | [Translate](https://translate.google.com) a text                               | /translate en fr "Hello you!"                               |
|                | wiki             | Search on [Wikipedia](https://wikipedia.org)                                   | /wikipedia Einstein                                         |
|                | poll             | Create a poll                                                                  | /poll 2m30s "Where do we eat at noon?" "White" "53" "A dog" |
|                | urban            | Search on [Urban Dictionary](https://www.urbandictionary.com/)                 | /urban Einstein                                             |
|                | lyrics           | Search for [lyrics](https://www.musixmatch.com/)                               | /lyrics 21 Guns                                             |
| **Fun**        |                  |                                                                                |                                                             |
|                | chat             | Chat with an [A.I.](https://www.pandorabots.com/)                              | /chat Hello you!                                            |
|                | this_day         | Show events that happened [on this day](https://www.onthisday.com/)            | /this_day                                                   |
|                | leet             | Leetify a text                                                                 | /leet Hello you!                                            |
|                | joke             | Show a random [joke](https://icanhazdadjoke.com/)                              | /joke                                                       |
|                | dtc              | Show a random quote from [DansTonChat](https://danstonchat.com/)               | /dtc                                                        |
| **Image**      |                  |                                                                                |                                                             |
|                | gif              | Search for a [gif](https://giphy.com/)                                         | /gif hi                                                     |
|                | image            | Search for an [image](https://www.deviantart.com/)                             | /image elf                                                  |
|                | wallpaper        | Search for a [wallpaper](https://wallhaven.cc/)                                | /wallpaper elf                                              |
|                | suicide_girls    | Show a random [SuicideGirls](https://www.suicidegirls.com/) image (**NSFW**)   | /suicide_girls                                              |
|                | rule34           | Search for [rule34](https://www.rule34.xxx/) image (**NSFW**)                  | /rule_34 elf                                                |
|                | xkcd             | Show a random [XKCD](https://xkcd.com/) comic                                  | /xkcd                                                       |
| **Games**      |                  |                                                                                |                                                             |
|                | rps              | Rock-paper-scissors game                                                       | /rps rock                                                   |
|                | hangman          | Hangman game                                                                   | /hangman hard                                               |
|                | trivia           | Trivia game                                                                    | /trivia                                                     |
|                | russian_roulette | Russian roulette game                                                          | /russian_roulette                                           |
|                | slot_machine     | Slot machine game                                                              | /slot_machine                                               |
|                | roulette         | Roulette game                                                                  | /roulette black 5                                           |
|                | blackjack        | Blackjack game                                                                 | /blackjack 100                                              |
|                | dice             | Dice game                                                                      | /dice 5 100                                                 |
|                | lottery          | Lottery                                                                        | /lottery 3                                                  |
| **Currency**   |                  |                                                                                |                                                             |
|                | coins            | Show coins for you/a user                                                      | /coins @Someone                                             |
|                | leaderboard      | Show server leaderboard                                                        | /leaderboard                                                |
|                | transfer         | Transfer coins to a user                                                       | /transfer 100 @Shadbot                                      |
| **Music**      |                  |                                                                                |                                                             |
|                | play             | Play a music                                                                   | /play E1M8                                                  |
|                | pause            | Pause the current music                                                        | /pause                                                      |
|                | stop             | Stop the current music                                                         | /stop                                                       |
|                | skip             | Skip the current music                                                         | /skip                                                       |
|                | repeat           | Repeat the current music/playlist                                              | /repeat playlist                                            |
|                | backward         | Going back in time for the current music                                       | /backward 1m20s                                             |
|                | forward          | Moving forward in time for the current music                                   | /forward 20m1s                                              |
|                | volume           | Set the volume                                                                 | /volume 100                                                 |
|                | name             | Display the name of the current music                                          | /name                                                       |
|                | playlist         | Display the current playlist                                                   | /playlist                                                   |
|                | shuffle          | Shuffle the current playlist                                                   | /shuffle                                                    |
|                | clear            | Clear the current playlist                                                     | /clear                                                      |
|                | bass_boost       | Drop the bass                                                                  | /bass_boost 150                                             |
| **Game Stats** |                  |                                                                                |                                                             |
|                | fortnite         | Show Fortnite stats                                                            | /fortnite pc Shadbot                                        |
|                | diablo           | Show Diablo III stats                                                          | /diablo eu Shadbot#2230                                     |
|                | cs               | Show Counter-Strike:Global Offensive stats                                     | /cs Shadbot                                                 |
|                | overwatch        | Show Overwatch stats                                                           | /overwatch pc Shadbot#2230                                  |
| **Info**       |                  |                                                                                |                                                             |
|                | ping             | Show ping                                                                      | /ping                                                       |
|                | info             | Show information                                                               | /info                                                       |
|                | user_info        | Show user information                                                          | /user_info @Shadbot                                         |
|                | server_info      | Show server information                                                        | /server_info                                                |
|                | rolelist         | Show a list of users having a specific role                                    | /role_list @SomeRole                                        |
|                | feedback         | Send me a feedback                                                             | /feedback Hey, I can read this!                             |
|                | invite           | Show useful links & info                                                       | /invite                                                     |
|                | achievements     | Show user [achievements](https://github.com/Shadorc/Shadbot/wiki/Achievements) | /achievements @Shadbot                                      |
| **Admin**      |                  |                                                                                |                                                             |
|                | manage_coins     | Manage coins                                                                   | /manage_coins add 1500 @Shadbot                             |
|                | prune            | Prune messages in a channel                                                    | /prune 5                                                    |
|                | kick             | Kick a user                                                                    | /kick @Someone                                              |
|                | softban          | Soft-ban a user                                                                | /softban @Someone                                           |
|                | ban              | Ban a user                                                                     | /ban @Someone                                               |
|                | iam              | Attribute role(s) by clicking on a reaction                                    | /iam @SomeRole "Click on the emoji to get this role!"       |
|                | setting          | [Configure](https://github.com/Shadorc/Shadbot/wiki/Settings) Shadbot          | /setting                                                    |
