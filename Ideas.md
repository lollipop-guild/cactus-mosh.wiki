## Bouncer Pursuit

A bouncer appears and pursues the player to kick them out of the club. They have a very wide-rounded pursuit path based on how big the pit is - the bigger the pit the more the player and the bouncer mirror each other on opposite sides of the pit. Every time the player knocks someone into the pit, the bouncer will sway towards the hurt dancer as if checking on them, this buys the player more time to get away and to build up the pit. After a certain amount of time, indicated by the bouncer progressively getting angrier, the bouncer will charge at the player through the middle of the pit. When the bouncer reaches the middle of the mosh pit, they blow a whistle or yell to disband the pit and the dancers go back to a larger crowd. The player must build the mosh pit back up to avoid pursuit again. Maybe add a bouncer or two to progressively make it harder to last. Game ends when the player is caught by the bouncer.
A layer could be added to the music when this happens, kind of like the bongos when riding Yoshi in Mario World but spooky. 

## Force of moshage

You're a cactus in a moshpit. You're antics convert people around you into moshers. However, the more people who start to mosh, the harder it is to reach people who aren't moshing. 

## Rescue moshers

You're goal is to rescue people from the mosh pit. Your presence incites people to mosh even more.

## Mecanics

- ~~Individuals in the crowd start moshing when they reach a certain velocity.~~
- ~~Navigating the crowd becomes more difficult the more moshers there are.~~

### Dancing / Meter

- ~~Fill meter w/ dancing~~
- Dancing leads to more moshing
- ~~More moshers makes the meter rise faster~~
- ~~Deplete meter when not dancing~~
- Proximity to moshers makes the meter rise faster
- Collision to mosher makes meter rise
- Dancing makes the player move slower. Takes a few seconds to transition from dancing to walking
  - Kind of implemented with how acceleration works for the player

#### Alternative Dancing / Meter
- Fill the meter by inciting more dancers to mosh
- Each iteration of the filling the meter requires the next attempt to require more moshers be created than the last iteration
- Each successful fill of the meter introduces more bouncers to make the task difficult
- Meter depletes when bouncers calm moshers down and reduce the number of people moshing

### Camera

- ~~Game world big enough for panning camera~~

### Fruit & Player
- Flip sprites to match left and right direction

### Bouncer

- ~~Bouncer travels towards the densest area of **moshers**~~
- ~~The bouncer will cast a ray towards the player, if it collides with the player, then the bouncer will **dash toward the player**~~
  - Actually just uses the dot product and distance to determine if dashing should happen
- Spawns at a random position off screen
- ~~Bouncer detracts moshers to other areas of the screen~~
  - Could do this by setting a negative mosh weight
- Stops moshers from moshing.
  - Make this take some time
  - Add a particle effect of some sort to show the player that this happened
- Change visible attributes of the mosher depending on how fast and how much they have

### Music & Sound
- So, I've got the mosh animation using angry eyes and a frown. it's still adorable, but it is a contrast to the sort of contented bobbing that the fruit do before they are moshing. I'm wondering if we could play with that with the music too. Maybe layer and fade in some more distortion and heavier sounds or double-time power chords as the mosh crowd gets bigger and bigger. Like a transition from Green Day to Black Flag.
- Other stuff we talked about