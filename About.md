This repository is an render framework written in C++, using OpenGL and SDL. It's basic and serves as a testbed for myself. It's made with object-oriented programming in mind and aimed at speed and flexibility.
![Torus example](http://i.imgur.com/tWg9Wzb.jpg)

Features:
* SDL for window handling and input
* Core classes for common 3D objects
* Texture and OBJ model loader (wip)
* Shader support and basic camera/lighting
* Some example OBJs and textures included.

It's been interesting to make this from scratch as our school gave us a readymade DirectX-based framework back in the day and I've always felt that my graphics programming knowledge was limited. While I originally planned to do this in DirectX, I ended up picking OpenGL because it was new and more universally supported.

Feel free to use anything from it. 

Nick Vanheer
immersivenick.wordpress.com

## Things to make sure
- Project was made with Visual Studio 2015, might be that you have to recompile some of the OpenGL wrapper classes against your Visual Studio version. 
- Shaders require OpenGL 3.30. 
- OBJ files require to have position, texture coordinate and normal information. Texture coordinates aren't 100% working yet in the initial commit.
- You might have to set the additional include directories and dependencies in the project's properties in Visual Studio, but this should be done for you. 
- In order to run, the debug folder should contain SDL2.dll. In order to run outside of Visual Studio, the debug folder should contain the resources folder (containing the models/textures and shaders)
- stb_image is used to handle image loading
