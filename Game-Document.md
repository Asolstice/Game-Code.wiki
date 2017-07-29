**1) Sample Map Visual**

Default dimensions are 80x80 pixel, 16x9 squares. Total Dimensions = 1280x720

![Map](http://i.imgur.com/AJ0LdK2.png)

![Map](http://i.imgur.com/YO1GIlq.png)= Monster that threatens your overall score, follows designated path, start to end.

![Map](http://i.imgur.com/3InWwI8.png)= Defensive structure built to defeat monsters with their various abilities.

![Map](http://i.imgur.com/yK6lvSx.png)= Designated spawning point of monsters that will follow the pathway.

![Map](http://i.imgur.com/5L3tnvl.png)= The end of the route, where player’s score will be affected negatively.

![Map](http://i.imgur.com/aT4o1F4.png)= A boundary that controls the path monsters should take.

![Map](http://i.imgur.com/XYDoSNE.png)= Route that monsters should follow to reach from start to end.

![Map](http://i.imgur.com/6GsuYFc.png)= Hero Unit of the Deck, can be played instantly from the beginning.

![Map](http://i.imgur.com/9skbZpG.png)= Support cards such as familiars/augments.

![Map](http://i.imgur.com/SDozn3X.png)= When highlighting a selected card, this is a larger view of it.

![Map](http://i.imgur.com/pGzizWz.png)= Explanation of skills/side effects. Also includes a bit of lore.

![Map](http://i.imgur.com/iRrvujs.png)= Total Mana the player has, represented as a ratio.

![Map](http://i.imgur.com/79cy1bL.png)= Ends the building phase, and starts the wave.

![Map](http://i.imgur.com/r7MK6DT.png)= Remaining cards in the deck.

![Map](http://i.imgur.com/4RioP1N.png)= Indicates which wave you are currently on.

![Map](http://i.imgur.com/SUnVdE0.png)= Total Score thus far in the game.
	
**2) Gameplay - Loading Phase**
The following should be loaded during the loading phase.

1. Map = actual map for the stage loaded.

2. Wave Count = Wave Counter should be 1/(Wave)

3. Card Deck = Card Deck should be shuffled, and output initial X(four) cards.

4. Hero Card = Loaded onto the designated spot (in some grand fashion later)

5. Mana of Player = Determined by the hero unit



**Minor Checklist**

Map = Boundaries/Path Detector code done.

>All Maps should be assigned their own specific ID and contains below
1. Wave Count - Contains data on all enemies that will spawn on that wave. 
2. Ex. Wave1/2 = 5 Dogs
3. EnemyData - Information drawn from Monster Directory

>Player Data
1. Card Deck - Randomly rendered deck of cards(20)
2. Card information drawn from Card Directory
3. Hero Card - Information drawn from Card Directory
4. Mana of Player - Information drawn from Card Directory

Directory Information
>Map Data - Template = (ID,WaveCount,MaximumWave,MonsterID,Amount)
* (1,1,2,Dog,5)
* (1,2,2,Dog,5)

>Monster Directory - Template = (ID,Name,HP,ScoreValues) 
* (1,Dog,5,500)

>Card Directory - Template = (ID,Name,Type,StartingMana,ManaCost,Damage)
* (1,Fayth,Hero,5,0,5)
* (1,Gayth,Familiar,0,2,2)

Sample Cards will be provided during this phase.

Tell Dong to make them.

NOTE = Pathfinding will be done in Unity