## Debugging guidelines

3 basic things must be checked in our engine and I recommend clearing lib before doing this:

- The normal use of the engine, such as creating things, destroying them, moving them between parents, creating components, saving and that all this loads well.
Create objects with right click (with mesh), delete them, move them between parents, change a color or add a texture, if you have touched or created any component, create it,
save the scene, load it again and check that everything is fine including your component, especially your component. If your component is not saved in the scene, it does not exist in game and therefore it does not exist in the delivery.

- That our last VS scene is still loadable. (Especially if you've touched anything serialization, binaries, or resources)

- That our scene and functionalities in the game continue to be playable. Hit Play and check that nothing explodes.

Do you find a bug?
Go to Develop, repeat whatever you were testing to see if it explodes, if it works in develop and it doesn't in your branch, check your changes, it's probably something you do.
If it doesn't work in develop either, it's an error that we missed, please report it immediately.