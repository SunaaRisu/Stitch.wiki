1. Add this repository to your project folder. <br/>
   This repository uses submodules to compile dependencies like glfw from source. <br/>
   You need to clone it recursively. `git clone --recursive https://github.com/SunaaRisu/Stitch` <br/>
   If the repository was cloned non-recursively previously, use `git submodule update --init --recursive` to clone the necessary submodules. <br/><br/>

2. Add Stitch to your Stitch to your Project and add `Stitch/include` to your include paths. <br/>
   Until I found a fix for this you also need to add `Stitch/Stitch/vendor/glew-2.2.0/include` to your include paths.

   In Cmake a simple setup might look something like this:
   ```cmake
   cmake_minimum_required(VERSION 3.10)
   project(example VERSION 0.1.0 LANGUAGES C CXX)

   add_subdirectory(Stitch)

   include_directories(Stitch/include)
   include_directories(Stitch/Stitch/vendor/glew-2.2.0/include)

   add_executable(example src/main.cpp)
   target_link_libraries(example stitch)

   set_property(TARGET example PROPERTY CXX_STANDARD 23)
   ```
   <br/>

Now you can start building your app. A good start would be a [Display](./Documentation.md#windowing).