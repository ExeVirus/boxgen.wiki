# Quick Description

Boxgen is a set of lua files that consitute a whole program that accepts .obj files and approximates collision boxes for that mesh for Minetest. It is able to, when combined with [autobox](https://github.com/ExeVirus/autobox) (a mod), represent meshes larger than 3x3x3, which is a minetest specific restriction. It does so by representing a node (block) as multiple nodes, rather than one. These are programmed to act as one, and you can learn more about autobox on it's wiki later. 

Boxgen is built with customizability in mind. There are different goals of various mod creators for minetest and some want to optimize for accuracy, and some for speed. This project aims to appease both by allowing a user to specify the quality, minimum size, and accuracy of the generated boxes. 

# Detailed Discussion 

Meshes such as .obj files and .stl files and so on that we see in games and blender are represented purely with triangles. While this is the best way to represent 3d objects, it is not easy to use these sometimes thousands of triangles for collisions, becuase every triangle for one object must be checked against every other triangle in the collided object. 

Nearly all games therefore use simpler representations of collision boxes for colliion calculations. In minetest, we use *Axis-aligned bounding boxes* (AABB). Axis aligned just means these boxes are never able to be rotated, so up is always up for the boxes. Making this restriction makes calculating collisions extremely fast and is why minetest uses them.

Minetest further restricts bounding boxes by restricting all checks to within 1.5 distance of a node. A node (block in minecraft) is of size 1x1x1, but is centered so the top is 0.5,right is 0.5, front is 0.5 etc. So when I say "1.5" I mean you can't have bounding boxes extend more than 1 node away from the edge of a normal node:

![bounding box sizing example](/ExeVirus/boxgen/wiki/assets/boundingbox.jpg)