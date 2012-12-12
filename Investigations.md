## Hooking every draw into the asynchronous rendering engine

Currently, animations, transitions, drag and drop, and sprite animations hook into the asynchronous rendering engine in order to group layers that need to be re-rendered, and wait to render a series of node updates all at once, during each animation frame.  This is a great thing, and drastically improves draw performance.  I've also considered hooking every draw into the asynchronous rendering engine, including layer.draw() actions.

### Potential Problems

* could cause undesired side effects with respect to updating / rendering nodes.  There are bound to be cases when an application makes several updates to a node, and executes layer.draw(), and then begins to make more updates to a node without re-rendering it yet.  Unfortunately, since the first layer.draw() was asynchronous, the layer could be redrawn while the application was in the middle of updating nodes.  To remedy this problem, developers will need to be able to set whether or not all draw actions should hook into the animation engine, maybe with an attr like asyncDraw:true
