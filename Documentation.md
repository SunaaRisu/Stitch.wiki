## Contents

1. <a href="#Windowing">Windowing</a>
    1. <a href="#Create-Display">Create Display</a>
    2. <a href="#Display-Methods">Methods</a>
        1. <a href="#Display-Clear">Clear()</a>
        2. <a href="#Display-Update">Update()</a>
        3. <a href="#Display-IsClosed">IsClosed()</a>
2. <a href="#Test">Test</a>
3. <a href="#Test2">Test2</a>

---

<a name='Windowing'/>

## Windowing

The Display Class is used to create and edit a window.

Example:
```cpp
#include "Stitch/Core/display.h"

#define WIDTH 1080
#define HEIGHT 1080

int main() {
  Display display(WIDTH, HEIGHT, "Hello Stitch!");

  while (!display.IsClosed()) {
    display.Clear(0.1f, 0.1f, 0.1f, 1.0f);

    display.Update();
  }

  return 0;
}        
```

<a name='Create-Display'/>

### Create Display
```cpp
Display display(int width, int height, const char* title);
```

<a name='Display-Methods'/>

### Display Methods

<a name='Display-Clear'/>

#### Clear
Clears the buffer of the display.
```cpp
void Display::Clear(float red, float green, float blue, float alpha);
```
<a name='Display-Update'/>

#### Update
Switches buffers and polls for events.
```cpp
void Display::Update();
```
<a name='Display-IsClosed'/>

#### IsClosed
Checks if the window is closed by the user.
```cpp
bool Display::IsClosed();
```