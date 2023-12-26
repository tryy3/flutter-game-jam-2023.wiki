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

## Version todos
V0.3.0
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

v.0.3.1
- [ ] Flytta position render logiken till respektive komponent istället för Player komponenten
- [ ] För health/damage kort rendrera flera digit position
- [ ] Gör en clean up på alla const width/height i StarshipShooter klassen
- [ ] Justera positionerna på Health komponenten
- [ ] Lägg in regions och kommentarer i koder

v.0.4.0 - New and improved

The goal is to make some drastic changes to the UI and gameplay to make it a bit more enjoyable and actually thoughtout game and not just something made over a weekend.
- [ ] Rotate and move the foundation cards so they are facing the player
	- [ ] Add some number system to them
- [ ] Remake waste pile and stock pile into a hand
	- [ ] At the end of a round each player should get x amount of new cards
	- [ ] Have a max limit on the amount of cards you can have in your hand
- [ ] Start on a new card layout