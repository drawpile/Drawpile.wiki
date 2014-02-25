It is an unfortunate fact of life that a distributed system cannot be both consistent and responsive at the same time. In Drawpile, consistency (that each user has an identical canvas) is enforced by relaying each pen stroke through the server before applying them to the canvas. The server is in charge of redistributing the commands to each client in the same order. This is a simple way of ensuring each client's canvases are exactly the same. However, it comes with a price: latency.

The time it takes for a message to make a roundrip to the server and back can be fairly long. This causes the stroke to lag behind the pen, which can be extremely distracting. Luckily, there are tricks we can use to hide the latency.

### Lag hiding

In the *Network* tab of the preferences dialog, there is a box for selecting the lag hiding method.

Currently, the following methods are available:

* None - no lag hiding at all
* Quick - a thin red line is drawn to indicate pen strokes that haven't finished their roundtrip yet
* Simple overlay - like Quick, except an approximation of the brush stroke is used as a placeholder.
* Realistic - the real brush is used to preview the stroke

Which of these should you use? *Realistic* is typically the best choice, especially if you use pressure sensitive brushes. If you have a low latency connection to the server (e.g. when you are hosting the session on your own machine,) *Simple* or *Quick* are also good options.
