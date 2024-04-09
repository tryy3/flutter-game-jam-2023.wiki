# Backend ideas
## Introduction
This game is based around being able to play offline, locally, without any server related work.

But it would be interesting to have a project next to this where I can play around with server related tasks
but it shouldn't make this game "require" a backend, it should rather be optional to make some features more fun.

For example we could have a leaderboard, matchmaking (with ranks), multiplayer.

## Leaderboard
Leaderboard of some sort will probably be the first thing I implement, it's a feature where you can start off easy and
expand over time with more datapoints when needed.

But a problem with everything being done on the client and having a leaderboard on the backend is how do you "prevent"
cheating. Since this is a hobby project I wont be looking to make everything 100% secure, but still nice to have it
good enough.

### Solution 1 - Online mode
One way to do this is having actions being done on the backend, so everytime things like a card being generated or 
used it can be done on the backend, this allows the "session" to be controlled in an environment that we control.

But this requires being online while playing which I would prefer not to be the case.

### Solution 2 - Deterministic alghoritms
I like the idea of having randomized cards, abilities, bosses and so on, with the combination of player actions.

What we could do is still have it randomized but with a seed, so based on a specific seed anything that gets generated
will be based on a Deterministic alghortim.

Then when we upload the score from a game we can check on the backend and verify if it was a legit score.

The negative part about this is that we would need to upload all the actions done to verify that someone didn't "fake" some insane
cards and such. Which means it could potentially be a lot of data being sent. Here I think it's best to just start somewhere, see
what happens and minimize the data later, for example we might be able to limit the data to only player actions since everything
could potentially be generated on the backend. On other hand if a player is lucky and play a game for several hours it could end 
up being a lot of actions, including a lot of validation needed to be done on the backend.

Another consideration is that someone could potentially look for the "perfect" seed, if the seed is based on time we might be
able to put in some safety checks so people don't upload seeds that are like 1 year old and such. But I don't think this will be a big
issue at least for a leaderboard.

## Online multiplayer
With multiplayer we will need some type of server if we want to play online. It would be really nice if we can do it p2p
this would resolve most server infrastructure and only require us to have some server for the actual matchmaking.

## Matchmaking - Ranked
Eventually it would be cool if we could have some type of ranked system, it will require that the 2 ideas above to be completed first.
Some type of leaderboard or rather statistics to go based on and then a working online multiplayer game.

Depending on what stats I save will determine how this ranks are done. I think a easy way to get started is just having different tiers
based on the amount of games played vs win/lose ratio. Based on this 2 factors we can get started with ranks and as the game evolves
we could do some more advanced alghoritms.