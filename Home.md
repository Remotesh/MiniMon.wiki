Welcome to the MiniMon wiki!

This project is to emulate tile-based dungeon crawl games from my childhood. It is written with C++ using an open-gl intermediary library SFML.

Quick Design Explanations until I do Documentation:

GameObjects are decoupled into different Components (Input, Physics, Graphics) each new GO creates it's own components so that it ensures the components it needs it has.

AnimationContainers contain arrays of type Animation which are themselves arrays of type sf::IntRect. You can treat them like Two Dimensional Arrays.

The base layer of the world are represented by an grid of integers that correspond to specific tiles. There is an Enum class for layers that will correspond to draw calls to make sure things are drawn correctly from the ground up.

The Command input can be used to script behavior for GameObjects, I plan to have a full example of this soon.

Physics are not going to be super complex, I am currently working on them. Right now it is tile based but I am adding a low level weight and force calculation.