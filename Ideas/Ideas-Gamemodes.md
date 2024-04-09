# Introduction
The game currently have 2 main gamemodes with some sub options.

There is a player vs player gamemode where you fight opponents and then there is a player vs environment where you fight different bosses. For now only the PvE mode has a player amount option (1 or 2 players) but eventually I might add more options to the other modes.

## Player VS Player
The PvP mode is pretty simple, you get random card with different abilities such as healing or damage opponent.

The goal is to kill the opponent and then you win.

### Ideas
Eventually I want to add more elements into the gamemode such as buffing/debuffing, where you could for example get more cards each rounds, shield yourself from damage and even debuff for your opponents such as make them unable to use certain slots on their hand, slower regeneration and so on.

There is also the idea to add more players, depending on the game layout it's possible to make a total of 4 players. One problem with 4 players is knowing which person to target, here we could either make the user select someone or do similar to UNO where you select person next to you.
Doing the UNO selection would make it fun and interesting because then we can have cards that rotate, making certain cards effect the gameplay and not specific players.

Another aspect of multiple players is also teams, if we had 4 players then we could do 2v2 and such.

## Player VS Environment
PvE has similar elements as PvP the main difference is that you need to work together to kill some type of entity. Otherwise most elements of the game is the same

### Ideas
Some ideas from PvP can be used here too either directly or with some variations.

In PvE I might want to think about adding more players, in this gamemode I think the layout will be the bigger problem because it can easily feel very crowded. We want to have quite a few elements for the players such as a pile of cards that is easily readable, a hand of card that will be used when playing, stats like health and so on. And at the same time we want a Boss/enemy that also might have stats.
All this need to be rendered without feeling too crowded.

#### Selection of the target
I might want to think about adding an option to select specific target here. It would solve for future multi player and also certain boss ideas I have.

If I only have 1 enemy and a max of 2 players then it's not an issue. The target is always predictable, for example we know the boss entity and if a card heals your teammate then we can select the target by just finding the player that isn't the user.

But if I want bosses that could spawn "mini" enemies, then I have to figure out who to target.
In this case we have a few options.

**Option 1** We could randomize, just randomly select an enemy as the target. Similarily we could select based on certain criteria like the closest enemy to the player or the one with lowest health. 

**Option 2** Let the user target a player, at first I was thinking at the start of a *round* the player get to target preferred enemy. But I think a better solution would be that during a *turn* when a card is used a popup/selection can come up, pause the game and let the player select who to target. This would solve both enemy target but also teammates targetting, we could also support multi selection depending on card type.
#### Levels vs random bosses
I think in beginning I will keep it simple and just spawn random bosses from sort of list. But eventually I might want to add more options to the selection.

We could add some type of stage/level system, where you go from easy bosses to harder bosses that add more elements into the game.

Doing stages could still allow random bosses, think Phasmophobia with their ghosts, you have x ghosts but in their game you also have different clues and different difficulties.
So we could have random bosses like one that has a lot of health but low damage while another might spawn more entities so they can attack multiple times. Then for each stage they progressively get harder which could be a multiplier of some stats.

I believe adding randomization into the mix makes the game more fun but not as predictable, better for casual gaming but not when you might want some type of score system.
A possibility here is to add some setting for randomization vs predictable.

#### Different bosses
Here we can just list different boss ideas, this can either be a type of a boss or abilities, some ideas could be used in combination to create a boss.

##### Tanker
A boss with a lot of health but maybe low damage.
##### Spawner
A boss that can spawn multiple helpers, either overtime or in beginning.
##### Healer
If we have multiple bosses in one round or for example from Spawner. Then we can add a healer that can heal enemies with low health. In this situation target wont be a big issue, we can simplify it by always healing enemy with lowest health.
Or it could be that he can heal himself, for example for every turn he can both attack and heal himself, or choose to attack or heal.
##### Lifesteal
A boss that when attacking also steal certain amount of life from player to heal himself.
##### Debuffer
A boss that can add debuffs to player, for example a player will skip the next turn/round.
##### Multiple attacks
Either attack multiple people or attack same/random player multiple times.
