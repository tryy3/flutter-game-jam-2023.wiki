## Changelog
V0.1.0
* Första version
 
V0.2.0
* Fixade resolution så att det såg bra ut på TV
* Skapade ett enklare end game med hjälp av flutter BloC
* Programmerade om health bar så att den är med dynamisk och funktionell
* Små bugfixar

V0.3.0
* Programmerade om alla komponenter och deras lifecycle, så att allt utgår nu från Player. Först skapas en Player som sen skapar upp resterande komponenter som childs.
* Programmerade om spelets lifecycle och event så att dem använer BloC istället så att allt är event baserat.
* Diverse bugfixar.

V0.4.0 - 
One of the bigger updates on the UI so far. The goal of the update is to introduce a more thoughout game where I have taken previous inputs and applied to the game. The game rules will change quite a bit but become more senseable on how to play.c

## Version todos
### V0.3.0
- [x]  Programmera om komponenter så att dem är child av Player
	- [x] Unicorn
	- [x] Waste Pile
	- [x] Stock Pile
	- [x] Foundations
	- [x] Health bar
- [x] Spelets lifecycle och BloC baserat
- [x] Under en turn så kan knappen bli "grå markerad"
- [x] Add obisdian documentation to github
- [x] Clean up
- [ ] Update of libraries
- [ ] Release

V0.4.0 - New and improved

The goal is to make some drastic changes to the UI and gameplay to make it a bit more enjoyable and actually thoughtout game and not just something made over a weekend.
- [x] Rotate and move the foundation cards so they are facing the player
	- [ ] Add some number system to them
- [x] Remake waste pile and stock pile into a hand
	- [x] At the end of a round each player should get x amount of new cards
	- [x] Have a max limit on the amount of cards you can have in your hand
- [x] Start on a new card layout
	- [x] Should include a description of the card
	- [x] Proper value indicator (damage/health)
- [x] Move the position rendering logic to the component onLoad/Initialization instead of Player
- [ ] Clean up the config/const variables in StarshipShooter class
- [x] Adjust position of all components (Health included)
- [ ] Clean up and comment the code

### V0.5.0 - Gamemode
#### Goal
The goal of this version is to focus on PvE and singleplayer to allow more gamemode and variations. Currently the game is very heavily focused on PvP but I want this game to be more social and casual. I will still keep the PvP but wont do much focus on it.

Realistically the PvP wont be effected much, the main difference between PvP and PvE is determined by who get damaged, currently no other elements will be changed.

#### Tasks
 - [ ] Add a new UI when the game is launched
	 - [ ] There should be an option to select PvP, PvE - 2 players, PvE - 1 Player
 - [ ] Add the PvE gamemode
	 - [ ] Create a simple boss entity
	 - [ ] Add some more cards that is PvE specific, for example healing teammates
 - [ ] Add events to the Information Section