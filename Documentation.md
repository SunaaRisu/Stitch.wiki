## Contents

1. <a href="#Windowing">&ldquo;Windowing&rdquo;</a>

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
