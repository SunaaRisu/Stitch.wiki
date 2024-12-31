## Contents

1. <a href="#Windowing">Windowing</a>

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

### Create Display
```cpp
Display display(int width, int height, const char* title);
```
### Display Methodes
#### Clear
Clears the buffer of the display.
```cpp
void Display::Clear(float red, float green, float blue, float alpha);
```
#### Update
Switches buffers and polls for events.
```cpp
void Display::Update();
```
#### IsClosed
Checks if the window is closed by the user.
```cpp
bool Display::IsClosed();
```