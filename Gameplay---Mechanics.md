

#AI

The AI created for this game is in part adapted from [Anton Pantev's Unity Movement AI Library](https://github.com/antonpantev/unity-movement-ai).

Every enemy possesses a radius on which upon the player entering will trigger the enemy to go aggressive, called a hunting radius. To break off this aggressive state the player must exit (depending on the enemy) an extended radius.

## Zombie

The Zombie enemy uses an adapted version of the PersuteUnit script. This unit is immobile until the player enters it's hunting range, which triggers the unit into persuing the player. This unit causes contact damage to the player, on doing so the unit immobilizes itself for a few seconds to allow the player to reposition.

##Fire Priest

The Fire Priest enemy uses an adapted version of the Wander2Unit script. This unit wanders around the room, momentarily stopping and attacking the player with a fireball when the player enters it's hunting range. The projectile fired will try to predict the player's next position based on the direction of the movement of the player when he entered the hunting radius.

##Bacchus

The Bacchus enemy uses an adapted version of the FollowPathUnit script. This unit follows a rectangular like path, throwing an attack that on hit will cause damage and cause a drunk state on the player. This unit is invulnerable while in movement, damaging the player if he touches him or uses his main weapon to attack. The unit can be stopped by making it collide with the retractable gates located in it's path.