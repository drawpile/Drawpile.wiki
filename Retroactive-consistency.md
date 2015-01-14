Retroactive consistency (or retcon for short) is the new lag prevention method introduced in Drawpile 0.9.7.

Drawpile uses a central server to enforce a consistent serialization of operations affecting the drawing board. This means each operation has to make a roundtrip through the server ensure it is applied in the same order by each user. Until version 0.9.7, *preview strokes* were drawn on a temporary layer to hide the latency between user input and brush strokes actually appearing on screen.

Drawpile 0.9.7 does away with preview strokes and introduces a new method that offers true zero latency drawing. The new method builds on the undo functionality introduced in version 0.8.0. Instead of enforcing strict consistency, strokes are committed directly to the drawing board and inconsistencies are corrected afterwards.

If we think of an operation as a function that takes the current drawing board state as a parameter and returns a new modified board, the state of the drawing board at some point n in the session history is B = B<sub>0</sub> * f<sub>1</sub> * f<sub>2</sub> * ... * f<sub>n</sub>.

Until now, we've treated every *f* as non-commutative, meaning f<sub>1</sub> * f<sub>2</sub> ≠ f<sub>2</sub> * f<sub>1</sub>. An example of a noncommutative operation is two overlapping brush dabs: the order in which they are applied matters! In collaborative systems, these kinds of operations are called *causally dependent*, while commutative ones (e.g. non-overlapping brush dabs) are *concurrent*.

In practical use, however, users will avoid naturally drawing over each other. This means the vast majority of operations (by different users) are concurrent, meaning although the operations were applied in different order, the state of the drawing board is the same as if they had been applied in the canonical order. So far, Drawpile has been optimized for the rare worst case scenario where every operation is causally dependent!

So, instead of waiting for the operations to finish their roundtrip, we apply them immediately and keep track of them in a *local fork* of the session history. When a causally dependant operation is received---which should be fairly rare---we roll back the drawing board and reapply the operations in the canonical order.

## Local fork

[[images/retcon-1.png]]

When drawing, a local fork is created at the end of the session history (if it doesn't exist already) and the new command is appended to it. The commands are applied to the canvas immediately.

[[images/retcon-2.png]]

Concurrent commands (in case of brush strokes, this means the stroke bounding rectangles do not intersect) from another user are appended to the mainline session history as usual. The local fork is no longer at the end of the history.

[[images/retcon-3.png]]

When our own command has made the round trip, it is appended to the mainline history and removed from the local fork.

[[images/retcon-4.png]]

A problem arises when an incompatible command (causally dependant of any command in the local fork) is received.

The inconsistency is resolved by rolling back the canvas to some point before the local fork, then moving the local fork to the end of the history and replaying the commands.

[[images/retcon-5.png]]

Finally, it is possible that we receive one of our own commands that does not match the tail of the local fork. This is rare, but not necessarily an error: our command may have been filtered away due to a lock, or the session operator may have undone an action on our behalf.

This is also resolved by rolling back and replaying, except instead of moving, the local fork is discarded altogether.

## Undo
But how will undo/redo work with a forked session history? We will bypass the problem by ignoring undo commands in the local fork. Instead, we will only execute them when they are added to the mainline history. This simplifies the algorithm, at the expense of sacrificing the lag-freeness.

Now, let's recap how undo works in Drawpile. When an undo command is executed, the session history is searched for the latest undoable undopoint *UP*. It, and all commands after it (of that user) are then marked as undone. The canvas state is rolled back to some savepoint *SP* (a savepoint is typically created at every undo point), such that *SP≤UP*. All not-undone commands from *SP* on are then replayed.

The problem now is that since the local fork precedes the undopoint, *SP=UP* will already contain the effects we are trying to undo!

Luckily, the solution is simple: we prohibit the creation of savepoints after the fork point. This way, every *SP* is guaranteed to never contain effects that are not yet in the mainline session history.

Now, since *SP* preceeds the local fork, we can also safely move the fork to the end of the history before rolling back.
