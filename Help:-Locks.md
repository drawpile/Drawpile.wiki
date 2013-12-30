Drawpile has no less than four different ways of locking the drawing board or parts of it. Locks can only be set and released by the session owner. Each lock type is independent. Removing one lock will not affect the others.

## Session lock

[[screenshot_sessionlock.png]]

First there is the session lock. It can be set from session menu or with the keyboard shortcut "Ctrl+L".
The session lock prevents all drawing by all users. If someone is misbehaving, this is usually the lock to use until the offending user is removed or a more finegrained lock is put in place.

## User locks

[[screenshot_userlock.png]]

Next we have user locks. A user lock prevents the locked user from drawing, but does not affect anyone else. If the "Allow drawing" box from the "Advanced" tab of the host dialog is unchecked, users will be automatically locked when they join the session. User locks can be set and removed from the user list box.

## Layer locks

[[screenshot_layerlock.png]]

Layer locks prevent access to specific layers. There are actually two different layer locks: general layer lock and exclusive access control. The general layer lock is like the session lock: it prevents all users from drawing on the layer. Sometimes, however, you want only certain user(s) to be able to draw on certain layers. This is where the exclusive access control comes in. In the layer lock menu, simply select the users who should be allowed to draw.

Additionally, the layer controls (add,delete,change opacity, etc.) can be locked for regular users. The control lock is set by default. When the layer control lock is in place, only session operators can modify the layer parameters.