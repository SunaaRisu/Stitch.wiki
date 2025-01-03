## Contents

1. **[Windowing](#Windowing)**
    - [Create Display](#Create-Display)
    - [Methods](#Display-Methods)
        - [Clear()]("#display.Clear()")
        - [Update()]("#display.Update()")
        - [IsClosed()]("#display.IsClosed()")
2. **[Shader](#Shader)**
    - [Create Shader](#Create-Shader)
    - [Methods](#Shader-Methods)
        - [Bind()]("#shader.Bind()")
        - [Update()]("#shader.Update()")

<br/>
<hr style="border:2px solid gray; background-color: gray;">
<br/>

## Windowing
```cpp
#include "Stitch/Core/display.h"
```

The Display Class is used to create and edit a window.

Example:
```cpp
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

### Display Methods

#### display.Clear()
Clears the buffer of the display.
```cpp
void Display::Clear(float red, float green, float blue, float alpha);
```

#### display.Update()
Switches buffers and polls for events.
```cpp
void Display::Update();
```

#### display.IsClosed()
Checks if the window is closed by the user.
```cpp
bool Display::IsClosed();
```

<br/>
<hr style="border:2px solid gray; background-color: gray;">
<br/>

## Shader
```cpp
#include "Stitch/Renderer/shader.h"
```

The Shader Class is used to create and use shaders. To this point shaders with a .shader extension are used. This file needs to contain a Vertex Shader and a Fragment Shader. Each Shader is indicated by a #shader followed by the type of shader.

Shader Example:
```glsl
#shader vertex
#version 330 core

layout(location = 0) in vec4 positions;

void main()
{
  gl_Position = positions;
};

#shader fragment
#version 330 core

layout(location = 0) out vec4 color;

void main()
{
  color = vec4(0.9, 0.3, 0.8, 1.0);
};
```

### Create Shader
```cpp
Shader shader(std::string &filePath);
```

### Shader Methods

#### shader.Bind()
Binds the shader.
```cpp
void Shader::Bind();
```

#### shader.Update()
Updates the shader.
```cpp
void Shader::Update();
```
