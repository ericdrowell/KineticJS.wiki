### Hooking every draw into the asynchronous rendering engine

Currently, animations, transitions, drag and drop, and sprite animations hook into the asynchronous rendering engine in order to group layers that need to be re-rendered, and wait to render a series of node updates all at once, during each animation frame.  This is a great thing, and drastically improves draw performance.  I've also considered hooking every draw into the asynchronous rendering engine, including layer.draw() actions, but have currently decided against it for the following reasons:

* could cause undesired side effects with respect to updating / rendering nodes.  There are bound to be cases when an application makes several updates to a node, and executes layer.draw(), and then begins to make more updates to a node without re-rendering it yet.  Unfortunately, since the first layer.draw() was asynchronous, the layer could be redrawn while the application was in the middle of updating nodes.
