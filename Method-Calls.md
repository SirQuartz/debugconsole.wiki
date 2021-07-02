The console will accept manual methods calls on any node within your scene including singletons.

## Calling a method
All you need to do is type `Object.method` where "Object" is the exact name of your node as it appears in your scene tree, and "method" is the name of the method you want to call. The method you call can be a built-in or inherited method from the node, as well as be a custom method in a script attached to the node.

There are two conditions that must be met in order for this to work. First, it will check that the node actually exists somewhere within your scene, then it will check if the node has the method your attempting to call, if both return true, then it will call the method.

##
Arguments
The debug console can currently accept up to three arguments separated by spaces.

## Example
#### Methods with no arguments
---
`Label.hide`: if I type that and there is a node in my scene named "Label" that has the method "hide", it will call that method.

#### Methods with arguments
---
`Label.set_scale Vector2(2,2)`: You can use arguments by separating them with spaces, up to three of them.