The mechanics refered here are the ones that were implemented in the prototype.

#Player

The player can move in 8 directions, up, down, left, right and the directions inbetween these.
The main weapon is a sword which has a swing like strike covering approximately a 180º area.
As sub weapons the player can choose between a small 360º anti-projectile shield or a crossbow which launches a projectile in the direction the player is currently facing.
The player can choose between two abilities, a dash which quickly covers a small distance or a throwable fireball which will travel a small distance and burn for a few seconds on the area it stops damaging enemies who touch it.

#Traps

##Webs
The web is a trap which upon stepping will reduce the player's speed. This effect does not stack when multiple webs are stepped upon.

##Drunk Vines
Upon passing beneath the vines the player's movement controls will be swapped to their oppossite counter-parts for a few seconds. This effect is not renewed upon passing the vines again while still in a drunken estate.

##Wall mounted arrow traps
These traps fire arrows in a certain direction every few seconds.

#Structures

##Altar
The altar allows a player to switch his sub weapon and abilities.

##Owl Statue
This structure is composed of two parts, the button/actual structure part of it and a barrier gate. Upon pressing the button the barrier gate will change the state it is currently in, either rising or lowering itself, thus allowing/blocking the movement of units through the area it covers.

##Faun Statue
This structure emits an aura which when touched upon the player will send him block it's movement controls and randomly steer him for a few seconds before returning him control.

#AI

The AI created for this game is in part adapted from [Anton Pantev's Unity Movement AI Library](https://github.com/antonpantev/unity-movement-ai).

Every enemy possesses a radius on which upon the player entering will trigger the enemy to go aggressive, called a hunting radius. To break off this aggressive state the player must exit (depending on the enemy) an extended radius.

## Zombie 

The Zombie enemy uses an adapted version of the PersuteUnit script. This unit is immobile until the player enters it's hunting range, which triggers the unit into persuing the player. This unit causes contact damage to the player, on doing so the unit immobilizes itself for a few seconds to allow the player to reposition.

##Fire Priest

The Fire Priest enemy uses an adapted version of the Wander2Unit script. This unit wanders around the room, momentarily stopping and attacking the player with a fireball when the player enters it's hunting range. The projectile fired will try to predict the player's next position based on the direction of the movement of the player when he entered the hunting radius.

##Bacchus

The Bacchus enemy uses an adapted version of the FollowPathUnit script. This unit follows a rectangular like path, throwing an attack that on hit will cause damage and cause a drunk state on the player. This unit is invulnerable while in movement, damaging the player if he touches him or uses his main weapon to attack. The unit can be stopped by making it collide with the retractable gates located in it's path.