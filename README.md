# Star-Combat-Official

## Development log
### 12/6/2026
**Finally got rid of the clipping bugs**

The clipping bugs are finally fixed, how i did it was having a separate sprite for collisions. Before all of the collisions where controlled by the player's visual sprite, wich, (if you've played the game) literally moves all over the place on the screen, even when you aren't trying to move the player which caused a whole load of problems, so instead i made it so the player you see is only a visual display, the wings latch on to it and enemies detect that, however the walls use the hitbox for the player instead, since it doesn't move.


### 11/30/2026
**Created and added multiple songs**

Created the songs: Empathy, A New World, and Cold Tears.
### 11/27/2026
**Added Speed warning as a temporary fix to the clipping bug**

Because i couldn't fix the bug, i added a warning when changing speed beyond 2, the warning will tell you that you may clip through walls due to the speed being too high.

**Chagned BONK collision system & Found bugs**

I changed some parts of the collision system because I found some bugs, i fixed most of them, however, there is one bug i wasn't able to fix. When a player creates a glitcher, as you know, they can change the speed, but i noticed that the higher the speed, the stronger the bug, it mainly becomes a problem when the speed is around 2.

**Added BONK collision system**

With this new collision system, you are WAY less likely to clip through walls like you're about to fall into the backrooms, the reason I named it the "BONK" system is because when you dash inside of buildings you start to bounce around and bonk into even more walls.

**Moved movement code to the wall sprite**

Self explanatory.

### 11/26/2026
**Fixed a delph bug with researcher 1**

Self explanatory.

**Added the BETA TEST token**

To make it easier to tell if you're playing on a beta version of the game, at the top right corner of the screen i added a transparent token that has the word `BETA` on it.

**Modified HUD**

To get more clone headroom, I changed the hud so when entering the city the ATK_HP display text, Wave display text, boss_hp text and boss_name text dissapear.

**Modified attack system**

Due to the attack system creating way too many clones, I disabled attacks when inside of the city, this is necessary because the city needs as many free clones as possible. (even though turbowarp grants infinite clones, I still want the city to be usable in vanila scratch.)

**Modified enemy system**

Changed the enemy system so entering the city causes them to disappear, this also applies to bosses.

**Created Repository & DevLog**

This is the day I created the Repo for Beta versions of the game and the devlog, if you are reading this, welcome :)
