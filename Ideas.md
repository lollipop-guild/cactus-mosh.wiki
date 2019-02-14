## Force of moshage

You're a cactus in a moshpit. You're antics convert people around you into moshers. However, the more people who start to mosh, the harder it is to reach people who aren't moshing. 

## Bouncer Pursuit

- ~~A bouncer appears and pursues the player to kick them out of the club. Maybe add a bouncer or two to progressively make it harder to last. Game ends when the player is caught by the bouncer.~~

## Player Instructions
- Animation for space to dash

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

### Environment
- Light texture
- Tables

### Music & Sound Effects
- Maybe layer and fade in some more distortion and heavier sounds or double-time power chords as the mosh crowd gets bigger and bigger. Like a transition from Green Day to Black Flag.
- Bouncer as audio source for bouncer track