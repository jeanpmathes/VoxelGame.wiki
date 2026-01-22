# The First Block
The first goal is to render a single textured block:

![First Block](https://user-images.githubusercontent.com/49759783/72908449-c2dc4d00-3d35-11ea-9721-7e6e199f5751.png)

While there are some problems with the perspective, this is a great start.

# Some More Blocks
The next step is to add different blocks (grass, dirt and stone) and render multiple blocks on screen. For this, a block class is created; for every block, only one instance exists. References to these three instances are stored in a 3D array with the size 32x32x32. This means that 32768 blocks are rendered every frame. And for every block, multiple GL calls are made, which leads to a lot of lag. Therefore, the next step is to optimise rendering and maybe reduce the amount of blocks.

![Many Blocks](https://user-images.githubusercontent.com/49759783/72931071-845a8880-3d5d-11ea-93f1-80d8df046e3f.png)

# Textures
Before the chunk rendering can be optimised, the way textures work has to be changed. The best way to set the textures is a texture atlas (a single texture that contains all block textures), because it requires only a single call to bind it and does not have to be changed for every block. Here is the current texture atlas, which was created by the game at runtime:

<img src="https://user-images.githubusercontent.com/49759783/73126658-d269c900-3fb5-11ea-9c2a-a0bc7911bcc7.png" width=512 align=center>

There is, however, an alternative to a texture atlas, which will be explained later.

# Sections
Instead of rendering every single block, sections of the world (32x32x32) can be rendered at once. Every section creates a mesh of all visible blocks that it contains and renders only this mesh. This increases the performance and allows to have more blocks than before. However, a new problem arises: With a higher number of sections, the program requires too much memory. 

![Many Sections](https://user-images.githubusercontent.com/49759783/73677028-b9e46780-46b5-11ea-82fc-4ff7c980c7e1.png)

# Transparency?
The most basic form of transparency is not to render every part of a block where it should be transparent by discarding the fragments. This does not support blending, but it is enough for most blocks. This was not the only new thing in these steps; a new block type was added: the cross block.

![Grass, glass and leaves](https://user-images.githubusercontent.com/49759783/73854620-191bb680-4833-11ea-9c17-b7ce737bc5a4.png)

# Chunks and Worlds
Instead of storing all sections in one big array, a column of 32 sections is combined in a chunk. And these chunks are then stored by the world. One optimisation for creating the section mesh is to check blocks in neighbouring sections, which reduces the memory usage as each section mesh is now smaller. Another optimisation is to replace the three-dimensional block array with a one-dimensional array, because normal arrays can be accessed faster. Furthermore, instead of storing references in the arrays, ushorts can be used. This reduces memory usage a lot but increases performance usage as the numbers have to be converted to Blocks.

# Very Basic World Generation
World generation is an important part of a voxel game. This first version does not really generate interesting worlds, but it allows us to test the basics. World generation is like a mathematical formula: You enter coordinates and get the block that should be there. This allows for the generation of new chunks after other chunks have already been created that seamlessly fit together. In this basic version of worldgen, two options are available: flat and sine.
Flat:

![Flat](https://user-images.githubusercontent.com/49759783/74866514-4bf59c80-5353-11ea-9fb4-eefa981a9423.png)

Sine:

![Sine A (with a small error)](https://user-images.githubusercontent.com/49759783/74866569-629bf380-5353-11ea-8441-3beda8629e63.png)
![Sine B](https://user-images.githubusercontent.com/49759783/74866606-734c6980-5353-11ea-857e-2681dd29d49a.png)
![Sine C](https://user-images.githubusercontent.com/49759783/74866657-82cbb280-5353-11ea-9c93-3b2bc45dd827.png)

# Using Noise
Because simple mathematical functions do not really create great worlds, it is better to use noise functions like Perlin noise. The worlds still look boring, but it offers mountains, empty lakes and caves. The noise functions are called very often, which massively increases load times. Because of that, the method generating a single block is replaced by a method that generates an entire column of blocks.

![Cave](https://user-images.githubusercontent.com/49759783/74980397-ac0e4080-5430-11ea-9786-96a835a5629b.png)
![A new world](https://user-images.githubusercontent.com/49759783/74980407-ae709a80-5430-11ea-8397-938a60c2f74a.png)

# Physics and Collision
Physics and collisions are important elements of nearly every game. The physics calculations mainly use some simple calculations like F = m * a (force = mass * acceleration) and v = a * t (velocity = acceleration * time). The player has a position which is changed every game update according to velocity, forces like gravity, and the user input. Before the movement is applied to the position, the target position is checked using AABB (Axis-Aligned Bounding Box) intersection checks.

# Block Selection
Before destroying or placing blocks, the location for destroying/placing has to be selected first. For this, all blocks that are on a ray are selected using a voxel traversal algorithm, and then it is checked if the bounding box of the ray intersects the block.

![Selected Block](https://user-images.githubusercontent.com/49759783/76685974-2b4df900-6618-11ea-9ee6-f46b283839bd.png)

This also works for blocks with unusual bounding boxes.

![Flowers](https://user-images.githubusercontent.com/49759783/77341802-92ae2c00-6d2f-11ea-8d7c-ddb6d1cde3b3.png)

# Building and Destroying
The most important aspect of a voxel game is the ability to change the world. Both building and destroying are such changes to the world; in both cases, one block has to be replaced by another. Then the changed section has to be remeshed.

![First building](https://user-images.githubusercontent.com/49759783/77851429-73a11580-71d9-11ea-8341-162c8ecbf88d.png)

# Block Updates
Sometimes blocks have to react to a change in their environment. One example of this is plants like the grass and flowers, which have to be destroyed when there is no block beneath them. To achieve this, when a block in the world is changed, the surrounding blocks receive a block update.

# Asynchronous Chunk Generation
Currently, the world has a fixed size, but the goal is that new chunks are added whenever the player moves. For this to be possible, chunks have to be generated asynchronously unless one wants to freeze the game every time the game generates a new chunk.

# New Chunks
When the player moves, the area around it is checked, and new chunks are added when needed. The meshing process is split over multiple update steps to reduce the impact on the frame rate. But with new chunks being added when the player moves, another system becomes very important: deleting no longer needed chunks.

# Saving and Loading
Deleting no longer needed chunks is necessary, as only a limited amount of processing power and memory is available. But if they are just deleted, every change to the world is lost forever. That is why saving and loading are required. There are many different ways to save an object. A simple to use but not optimal way is to use binary serialisation, which produces smaller files than, for example, JSON serialisation.

# Rotating Blocks
Some blocks, like the log, should offer a way of rotating them so they can be used in a more flexible way. One simple method to achieve this would be to add multiple different blocks with different textures, but it would be a waste. A much better way is to give every block some memory where it can store data like its orientation. But how should this memory be stored? Because short integers are used to store the blocks, every block uses 16 bits of memory, all of which are used to store the block ID. If one would limit the amount of unique blocks to 2048 blocks, the highest block ID would only require 11 bits to store it. This means that every block has 5 unused bits, and these can be used to store block data.

![Rotated Logs](https://user-images.githubusercontent.com/49759783/80739021-1bca3700-8b16-11ea-9b72-0d1f32aaed44.png)

# Array Texture
A texture atlas has many advantages over using many single textures, but there are also significant disadvantages. Texture cannot be automatically repeated, which is required for some mesh optimisations. Colours of different textures can affect other textures around them. UV coordinates are very small and not intuitive, as only a small part of the complete texture can be used. This is why Array Textures exist. They are a single object consisting of many different textures of the same size. To use them, in addition to sending UV and position data, an index has to be sent for every vertex.

# Random Updates
To simulate plant growth and allow blocks to change and adapt to their environment, random updates can be used. This means that every game update cycle a fixed amount of random blocks receive an update.

# Compacted Mesh Data
Currently, every vertex requires three floats for the position, two floats for the UV coordinates, one int for the texture index, and one uint to store the index. All of these values require 32 bits each, which is way too much, because many of these values never require that much space. The texture index, for example, would probably never require more than 15 bits. To solve this waste of bits, the meshing code has to compact all information into integers, and the shaders then have to get the information out of the integers that are sent to the GPU. More data than before, for example, normals, can be added to the compacted data, and it is still smaller than before. Not all blocks can use the same optimisations, so multiple [buffers](https://github.com/pershingthesecond/VoxelGame/wiki/Section-Buffers) are used.

# Simple Shading
As mentioned before, now additional data like normals can be given to each vertex. These normals can then be used by the fragment shader to create basic shading. While being far from a real lighting system, it still has some effect.

![Comparison](https://user-images.githubusercontent.com/49759783/83556171-b9e35f80-a50f-11ea-97e4-6cede9fc7214.jpg)

# Tint
Another type of data that can be added to every vertex is colour information. This can be used by blocks to create multiple variants without requiring many textures (see the checkerboard block below). Additionally, blocks can let the world decide a tint for them; this can be used to have different colours of plants.

![Checkerboard](https://user-images.githubusercontent.com/49759783/83679731-29c11b00-a5e0-11ea-878e-3c9627816072.png)
![Grass colors](https://user-images.githubusercontent.com/49759783/83679777-3e051800-a5e0-11ea-9e1c-d7ecc0ab5333.png)

# Compacted Meshing
The current meshing algorithm produces very inefficient meshes, which becomes obvious when seeing the wireframe version of it:

![Inefficient](https://user-images.githubusercontent.com/49759783/84771112-22830f80-afd9-11ea-90bb-bf090decabf7.png)

But luckily, there is a solution to this - many greedy meshing implementations can be found online. The core idea is to combine multiple faces or block sides into larger sides. One possible way to achieve this is to go through the section in rows, always checking if the current face can be combined with the previous face in the last row. Then it can be checked if the resulting face can be combined with any face in the previous row, that was already completely meshed. To simplify storing all faces, a system similar to a linked list can be used. The final result looks like this:

![Compacted](https://user-images.githubusercontent.com/49759783/84772031-a4c00380-afda-11ea-92c5-b5efa910897e.png)

While this type of meshing is a little bit slower than the previous type, the resulting meshes require less space.

# Interacting
Blocks like doors, gates, ... are only useful if there is a way to interact with them, so adding interactions is an important step. Whenever the player presses the interaction button, it is checked if the targeted block allows interactions - if it does, the method is called.

# Animated Textures
There are multiple possible ways of animating textures. One is to switch the image data on the GPU every frame so that the rendered texture changes. Another, simpler method is to have multiple textures and let the shader loop over them.

# Fluids
Adding fluids requires some new systems, including a way to schedule updates and the capability to render transparency. Transparency can be simplified by making it order-independent (OIT). The blended OIT approach used here is explained in [this](https://learnopengl.com/Guest-Articles/2020/OIT/Weighted-Blended) article. The basic idea is to first render everything opaque and then to accumulate all colours of transparent surfaces. The fluid simulations did not introduce much of a performance impact, but the constant remeshing when fluids flow is very noticeable.

Fluids are a different concept from blocks, and can exist in the same place as a block. Fluids have two properties: their density, which decides if they flow up or down, and their viscosity, which controls the flow speed.

Every position in the world can hold one fluid in eight different levels. Fluids follow some simple flow rules that simulate basic fluid behaviour. However, the flow is not physically accurate, as pressure and similar effects are not taken into account.

The game allows 31 different fluids. For every pair of fluids, different contact actions can be defined. All blocks can decide whether to allow liquid inflow or outflow.

# Cubic Chunks
Instead of using large columns as chunks, they could also be cubes. This allows a much higher world, just as explorable on the vertical axis as it is horizontally. The switch to a cubic chunk system itself is not too complex, but it introduces some problems which have yet to be fixed. The main difficulty is an increased frequency of chunk load/store operations. Furthermore, mountains and valleys are no longer completely visible, as the top/bottom chunks are not active.

# Numerical Limits
Add far positions (e.g. 50 million blocks out), and many of the game systems begin to fail. This is related to the floating-point inaccuracies. For mitigation, double-precision floats can be used, although this only pushes away the problem into an area where it can be ignored. As shaders favour single-precision floats, some critical calculations can be moved from the shader into standard game code.

# Better World Generation

To improve the world generation, it needs to become more complex. Different noise functions, biomes, interpolation between them, ...
All of this creates a basic surface, but decorations like trees are still missing.
There are many ways of adding them; for VoxelGame, the following is used:
After a chunk and enough neighbours are generated, the touching parts of the chunks can be decorated without problems. 
Because multiple sections are decorated together, structures that overlap multiple sections can be handled with ease.
One drawback of the specific implementation is that the generation is not deterministic, meaning that the order of chunk activation can change the decoration outcome.

![cacti](https://user-images.githubusercontent.com/49759783/206923220-a8e44ec6-2bd2-4362-9e02-09cc10a31c69.png)

# Modern Rendering API

Until now, the game has used OpenGL to render everything. This is perfectly fine for such a project, but to use modern developments like hardware-accelerated ray tracing, a different API is needed. Two options can be considered here: Vulkan and DirectX. Vulkan is cross-platform, while DirectX is created by Microsoft. As Windows is the only supported OS for this game anyway, DirectX was chosen. Porting all rendering to DirectX took a long time, not only because it is a lot of work, but also because DirectX is very different and much more complicated compared to OpenGL. Not only rendering, but window creation, input handling and much more were implemented in a custom C++ layer. This allows for reducing the required managed-to-native calls. With ray tracing, some effects like shadows and transparency become much simpler, but many of the functionalities rasterisation offers out of the box (e.g. mip-mapping) need to be re-implemented.

# Texture Combining

The previous texture system allowed loading of texture strips of 32x32 textures from left to right. Each full file was accessible by name, and the individual parts by index. The first obvious extension to that is to allow grids of textures, instead of a simple line. But this was just a simple refactor. The core issue that justified a rework of the texture system is the following: many textures contain similar or identical parts, for example, the side of a grass block is just a dirt block with an overlay on top. So the system was extended to allow defining textures in an XML format. The format describes how layers - which are other, already loaded textures - are modified with different modifiers such as colourise or blur, and then combined with the other layers. This allows much more consistency when creating textures.

# Sub-Biomes

The previous world generation essentially only used the pre-generated map to decide which biomes are placed down, but with map cell sizes of many kilometres, this meant that the world was very uniform. To bring in more variety, sub-biomes can be used to switch the style within a biome. They are generated based on cellular noise and thus are random, not depending on a climate simulation. Additionally, on oceans, two layers of sub-biomes exist: the normal ground layers, which are far below the water surface, and an oceanic layer around the water surface. This allows us to place terrain there, like icebergs. Another big change coming with this is a reduction in the map size. This reduces many of the issues with larger map sizes, like floating point problems, but also allows a finer pre-generation. Previously, a cell of the pre-generated grid spanned 200km; now it is just 200m. Many special biome rules can be simplified significantly through this - beaches, for example, where determined using an approximated gradient of the world height function. Now the generator simply needs to check whether an ocean cell borders a land cell.

![Icebergs in the ocean](https://github.com/user-attachments/assets/7ba5298a-ba05-4002-b895-b969218154f5)
![An oasis in the desert](https://github.com/user-attachments/assets/4e02dd3b-1aa2-441e-b07e-ae1b51b5dd82)

# Reworked Block Data and Definition System

To simplify the creation of new blocks, the block system is fundamentally overhauled. The first issue with blocks is that each of those has six bits of memory, which have to be accessed with bitshifts. This is hard to read and write, and also makes sharing of block behaviour harder. It also wastes combinations for blocks where fewer different states are needed, and some blocks need more, which is also not possible with the old system. The replacement system lets blocks define attributes, and each attribute then determines how many states it creates. By taking all attributes of a block, the total number of states can be determined. Chunks store the state ID and not the block ID in the new system. 

If this new system were applied to the inheritance-based old block definitions, there would still be issues with composability. This is why the behaviour system was added. It allows defining blocks as a set of behaviours. Behaviours communicate through events and aspects, where events are for cases with side-effects and aspects are used to calculate values from multiple contributions. Behaviours can require other behaviours, which can be used in cases where inheritance was useful previously. To give an example: Previously, snow was a GroundedModifiableHeightBlock, inheriting from ModifiableHeightBlock, which means that the code for Grounded was duplicated. In the new system, the relevant behaviours are just combined using a builder. This system makes composing the blocks much easier and works very well together with the attribute system.

<img width="1484" height="317" alt="image" src="https://github.com/user-attachments/assets/aa4f5888-7bc9-459d-890e-2a0a51347b9f" />

# Improving Visual Quality

The biggest issue with visual quality is aliasing. Post-processing anti-aliasing in the form of FXAA was easy to add, but mainly just made the image blurry. Increasing the rendering resolution is much better quality-wise, but has a too high impact on performance. Therefore, adaptive sampling is used, which increases the number of (ray) samples for a pixel if the variance of all previous samples is above a threshold. This achieves similar visual quality at a much smaller cost. Additionally, a more accurate skybox and a day-night-loop improve the look and pave the way for later steps. The images show the night-time skybox and the second shows which pixels have more samples taken, marked as red.

<img width="1800" height="900" alt="2026-01-22__20-43-50-044-screenshot" src="https://github.com/user-attachments/assets/3a6af7ba-11dd-42d3-847b-5bc89a893e4b" />
<img width="1800" height="900" alt="2026-01-22__20-43-44-177-screenshot" src="https://github.com/user-attachments/assets/98fbbe62-8e71-48f1-a65d-7c85241df910" />

