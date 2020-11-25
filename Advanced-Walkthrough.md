# PART I: Watertight Meshes

Okay, so you've downloaded or created a mesh and you want to use it in minetest and you have this great shiny tool called boxgen to do the heavy lifting for you. You run it through the boxgen and out comes... garbage:

<p align="center"><img alt="bridge.obj with bad collision boxes" src="https://github.com/ExeVirus/boxgen/wiki/assets/badbridge.jpg" min-width="360" max-width="800"></p>

Why is this happening? You guessed it, your object is not *watertight*. This means that if you submerged your object water would get inside your object. If you have many objects in one mesh, it means that at least one of them is not watertight. 

Another way to describe a mesh that is watertight is that there are no holes on the surface anywhere, every triangle is connected to 3 other triangles, every edge is touching 2 triangles, etc. 

This is extremely important for boxgen to work, because it has to figure out what is "inside" and "outside" the object. If there is a hole anywhere, then "inside" is technically the same as "outside". 

**Some things to know:**
- Even if an object looks watertight, it can be filled with holes.
- The fastest rendered mesh is often the *NOT watertight* one because it uses less triangles. We only use watertight meshes for calculating bounding boxes, and then we don't need them anymore.
- If your object comes from CAD, it's typically watertight. If it came from blender or similar, it's probably not. 

# Part II: Bridge.obj and Meshlab

The object I will be working with is a rickety bridge from a mod I will be releasing soon, and is a typical example of a game graphics model that is not watertight:

<p align="center"><img alt="bridge.obj" src="https://github.com/ExeVirus/boxgen/wiki/assets/bridge.jpg" min-width="360" max-width="800"></p>

Some tell-tale
