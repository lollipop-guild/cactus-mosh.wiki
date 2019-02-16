## Force of moshage

You're a cactus in a moshpit. You're antics convert people around you into moshers. However, the more people who start to mosh, the harder it is to reach people who aren't moshing. 

## Bouncer Pursuit

- ~~A bouncer appears and pursues the player to kick them out of the club. Maybe add a bouncer or two to progressively make it harder to last. Game ends when the player is caught by the bouncer.~~

## Game Flow
- ~~Animation for space to dash~~
- ~~Game over / restart overlay after caught by bouncer (display after player's Fall anim)~~

## Mechanics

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
- Add % complete reward for bumping into non-moshing fruit and turning them into moshers
- ~~Create meter icon and bar gfx~~
- Create level # indicator gfx
- Add some particle effects to the bar and level indicator when a the bar is maxed and a new level is reached

### Camera

- ~~Game world big enough for panning camera~~

### Fruit & Player
- ~~Player: Flip sprites to match left and right direction~~
- Stretch: Fruit flip to the direction they've been bump into by other fruit, objects, or the player
- ~~Player: Add knockback and fall animation~~
- Stretch: Fix some of the fruit animations to keep consistent mouths and eyes between animation transitions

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
- Wait 30 or so seconds at the start of each new game before pursuing the player. Give them enough time to read instruction posters and experiment with controls.

### Environment
- ~~Light texture~~
- ~~Tables~~

### Music & Sound Effects
- ~~Maybe layer and fade in some more distortion and heavier sounds or double-time power chords as the mosh crowd gets bigger and bigger. Like a transition from Green Day to Black Flag.~~
- ~~Bouncer as audio source for bouncer track~~
- ~~Muffled/exterior version of audio loop plays on menu screen~~
- Guitar and cymbal samples for button presses
- Stretch: General "club" noise (muffled voices and randomness)