We would like to have a graphical node editor like [Groot](https://github.com/BehaviorTree/Groot).

A huge advantage over Groot for us is that we are using Rust, so it is very easy to port it to WebAssembly.

We already have a working visualizer like this:

![image](https://user-images.githubusercontent.com/2798715/230787232-2fbab9ec-495e-40d9-bdbd-04cc6278a2ea.png)

But building an editor is a bit of challenge, because we have a textual representation that is not equivalent to the graphical form.
In particular, some information is lost during transforming from text to graphical representation, so converting it back to textual form loses it.
For example, variable declaration and comments are not part of the AST, so they are lost at the moment of parsing.

To be fair, I have to admit that XML can preserve comments and any extra information that can be part of the XML node graph.
However, XML suffers from poor editing experience by human hands, so no one bothers to try using textual and graphical editor interchangeably.
For example, Groot changes the port mapping order when it saves an XML, because port mapping is implemented as XML attributes.
It messes up human edits and impractical to use.
So you have to choose text or graphical form to edit consistently, otherwise the config will show a lot of false diffs in git commits.

## Node status monitor

A bit easier problem to approach is the node monitoring.
It is also implemented in Groot.
You can connect to a running behavior tree and show each node status in the visualizer.

In the example below, nodes with green background mean they have succeeded in the last tick, red mean failed, and dark yellow mean they haven't ticked yet.

![image](https://user-images.githubusercontent.com/2798715/230787593-528f9d7e-1e28-45c8-b104-b9037f9794bc.png)

However, this is also not trivial to implement, because it is "compiled" version of the behavior tree, so its visualization algorithm cannot be the same as plain behavior tree visualization.
In particular, if you have subtrees, they will be embedded into the main tree, making the whole tree huge.

I mean, _really huge_.
I tried to visualize it, but it was way too messy.

![image](https://user-images.githubusercontent.com/2798715/230787891-93475eac-b4d7-447b-8a69-664d63e1ce8f.png)

It's so huge and messy that I couldn't fit to a screenshot.

![messy-behavior-tree](https://user-images.githubusercontent.com/2798715/230789111-722df0c3-7b5e-4129-a13c-35da02591570.gif)

## Subtree folding

Now, what we can do is to group subtrees in a foldable node (indicated by a node with double frames) and let the user click and expand it.
In this way, you don't have to deal with the entire tree at once.

![image](https://user-images.githubusercontent.com/2798715/230788140-fdc1b940-a8b3-4579-92bf-f9a2ba998a8f.png)

The iamge below is after clicking a subtree node.

![image](https://user-images.githubusercontent.com/2798715/230788281-774b5a1c-0161-4008-b46b-aa02a89d2989.png)

However, the same subtree that are reused in multiple places cannot be factored to a single subtree pane, because the node status can be different among instances of the subtree.
So, if you try to expand subtrees to check the leaf nodes in a deep calls to subtrees, you will end up with a huge tree.

We can also show borders around expanded subtrees to indicate the boundary more clearly.

![image](https://user-images.githubusercontent.com/2798715/231214836-b2093739-c56f-4243-9fda-049c82d217f4.png)


## Scaling issue

One particularly annoying thing about egui is that it doesn't provide Affine tansformation, so you cannot zoom in/out to arbitrary scale by mouse wheel or something.
I'm providing with these 3 options for the scale, but I can't do much better, because font size does not scale linearly with the bounding box size of the text.

![image](https://user-images.githubusercontent.com/2798715/230788465-5f002963-ac3e-43be-ac35-c201cb181321.png)

If you try to scale by a linear factor of mouse wheel, the scale will mess up and your viewport will jump to somewhere far away.

https://user-images.githubusercontent.com/2798715/232289157-79347d82-c230-4c25-8ba9-55c6f6115854.mp4


## Minimap

We introduce a minimap on top right corner of the behavior tree visualizer, in order to mitigate the problem of navigating a huge tree. You can jump to an arbitrary position in the tree by clicking on it.

![image](https://user-images.githubusercontent.com/2798715/232287834-10ce28ea-2e80-4251-9556-a0e3bf6890b5.png)

https://user-images.githubusercontent.com/2798715/232288319-40695e3f-5550-499e-be01-5c5c0870bfd4.mp4
