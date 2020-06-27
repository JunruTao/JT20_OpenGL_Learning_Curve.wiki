# Document Home
Welcome to the JT20_OpenGL_Learning_Curve wiki!In this Wiki page, I will note down useful tips about creating OpenGL projects while learning and practising. The main source of these knowledge at the initial state are based on few [Udemy](https://www.udemy.com/) courses and other websites.

***

## Useful tips setting up GLEW & FLFW in Visual Studio

<ins>Before starting the visual studio</ins>, **[1]** do create a folder `ExternalLibraries` ; **[2]** place extracted pre-compiled glew and glfw folders (renaming is recommended,`GLEW` or `GLEW3` ,`GlFW32` or `GLFW64` ) under this new folder; and then **[3]** open visual studio and create the v.s. solution under the parallel directory; projects will appear under the subfolder of the solution. **[4]** <ins>Following the instructions bellow set up glew/glfw in Visual studio</ins>:

* Sub-System: `Console Application`

* **[4.1]** create a `.cpp` under <ins>Resource files</ins>

> Project -> Properties -> ..

**[4.2] <ins>[Configuration]</ins>:**

* Configuration: `[All Configurations]` | Platform: `[Win32]`
* C/C++:
  * General 
    * **Additional Include Directories:**
    1. `$(SolutionDir)/../ExternalLibraries/GLFW32/include;`
    2. `$(SolutionDir)/../ExternalLibraries/GLEW/include;`
    3. `$(ProjectDir)/header;`
    4. `$(ProjectDir)/source;`
* Linker:
  * General
    * **Additional Library Directories:**
    1. `$(SolutionDir)/../ExternalLibraries/GLFW32/lib-vc2019;`
    2. `$(SolutionDir)/../ExternalLibraries/GLEW/lib/Release/Win32;`
    3. `%(AdditionalLibraryDirectories)`
  * Input
    * **Additional Dependencies** `opengl32.lib; glew32.lib; glfw3.lib`

**[5]** And last but not least, Browse through here: `$(UserGLobalFolder)\ExternalLibraries\GLEW\bin\Release\Win32\` and find the dynamic linked lib file `glew32.dll` and make copies of it under every project directories(For V.S. under `$(ProjectDir)`). Maybe to avoid spend some time finding often, you can create a folder `/Assemblies` or `/Dynamic Libs` and place them there in order to make another copy.

**[6]** Try include headers: `<GL/glew.h>` and `<GLFW/glfw3.h>` then see if any include errors pop-up.