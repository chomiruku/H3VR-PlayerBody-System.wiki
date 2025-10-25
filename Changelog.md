# v2.0.0 (Unreleased)
* Add offhand method toggle for automatic or manual doublehanding
  * Inspired by JerryAr's doublehanding method, you can use the trigger to activate it instead of having automatic detection
* Add new template
  * This new template works for this new 2.0.0 system
* Add new documentation
  * (why is there no documentation at all)
* Add new tutorial
  * Because of the major changes, a new tutorial is in place
* Add more types of hand poses
  * More from the inital 9 (or i guess 7) hand poses
* Add manual exclusion system
  * Users can make manual exclusions for certain guns that look weird and set specific positions, rotations, and hand poses for them (like the AugA1 and KrissVector45 handguards etc. These specific examples included in the template)
* Add more hand animations
  * Trigger discpline and trigger pull
* Add new leg animations
  * I don't know if these are better, but they're different
* Add gameobject rotation toggle during playerbody build to toggle rotation when using certain hand poses
  * This is toggleable on any gripmapping, not limited to closedbolt or bolt action handles
* Add double handing method using JerryAr's method
  * This is toggleable during playerbody build
    * Not sure if i can have it toggleable ingame yet (will explore in future)
* Change order of hand poses
* Change number index based hand posing to gripmapping dictionary type
  * This allows for maintainability so you can have reordered hand poses without it being stuck to being "index 7" etc
    * Debugging will still use a number but it's cosmetic
    * This allows me to update and add more super specific hand poses in the future and not mess with any existing hand poses
* Change ik parenting logic
* Fix handguard grips
  * Previous method relied on offsets which messed up grips on handguards like on the G3A3
  * Current method directly uses transforms and doesn't use poseoverrides
* Fix alternate hand teleporting to main grip after releasing main hand
  * This needed hand locking logic
* Fix alternate hand teleporting to main grip when this hand is the first one to grab the gun on the handguard
  * This is fixed by the hand locking logic block
* Fix aggressive double handing detection
  * Distance is now configurable
* Fix bad hand poses
  * The original template wasn't configured much, and required fixing

## Older versions
v1.2.0 Fixed weird multiplayer issues. Hands now lock onto PoseOverrides, or if those don't exist, the interaction center.

v1.1.1 Fixed player not taking any damage.

v1.1.0 A bunch of features and fixes.

v1.0.0 Initial release.