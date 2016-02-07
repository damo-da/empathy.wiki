
There are going to be so many flavors of Empathy: LEmpathy(Linux + Empathy, made for linux but, works for any desktop), AEmpathy(Android + Empathy, not yet released), iEmpathy (iOS + Empathy, not yet released),
So choose the flavor you want to. And let's build Empathy in the flavor you like!

##Meeting Dependencies
Empathy has been kept away from unnecessary dependencies as much as possible, however, some dependencies must be met.
 
###Common Dependencies
**C++ Compiler**: To compile the C++ project.
**make**: To make the project
**cmake**: To intelligent `make` the project
**pkg-config**: Finding packages in an OS can be very hard. That's where `pkg-config` plays by locating these packages[Used by `CMake`].

**GLEW**:
To make Empathy platform-independent, some uniform libraries are required. Empathy at the very core is made in close relation with GLEW.

###LEmpathy

**GLFW3**
To show window, we need something. Let it be GLFW. 
 
**irrKlang**
To make music in LEmpathy aka LoonLight (MoonLight + Linux!) 

##Installing Dependencies

