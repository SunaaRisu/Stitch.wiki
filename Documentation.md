## Windowing
```cpp
#include "Stitch/stitch.h"
```

The Display Class is used to create and edit a window.

Window Example:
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

#### Clear()
Clears the buffer of the display.
```cpp
void Display::Clear(float red, float green, float blue, float alpha);
```

#### Update()
Switches buffers and polls for events.
```cpp
void Display::Update();
```

#### IsClosed()
Checks if the window is closed by the user.
```cpp
bool Display::IsClosed();
```

<br/>
<hr style="border:2px solid gray; background-color: gray;">
<br/>

## Shader
```cpp
#include "Stitch/stitch.h"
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

#### Bind()
Binds the shader.
```cpp
void Shader::Bind();
```

#### Unbind()
Unbinds the shader.
```cpp
void Shader::Unbind();
```

#### Update()
Updates the shader.
```cpp
void Shader::Update();
```

#### GetUniformLocation()
Returns the id of the searched uniform.
```cpp
int Shader::GetUniformLocation(const char* name)
```

## VAO
```cpp
#include "Stitch/vao.h"
```

The VAO Class is used to create vertex buffer, vertex buffer layouts and vertex array objects. 

VAO Example:
```cpp
// Vertices for a simple square
float positions[] = {
  -50.0f, -50.0f, 0.0f, 0.0f, // 0
   50.0f, -50.0f, 1.0f, 0.0f, // 1
   50.0f,  50.0f, 1.0f, 1.0f, // 2
  -50.0f,  50.0f, 0.0f, 1.0   // 3
};

VertexBufferLayout layout;
layout.Push<float>(2);
layout.Push<float>(2);

VertexArray va(positions, 4 * 4 * sizeof(float), layout);
```

### Create Vertex Buffer
```cpp
VertexBuffer vb(const void* data, unsigned int size);
```

### Vertex Buffer Methods

#### Bind()
Binds the Buffer.
```cpp
void VertexBuffer::Bind();
```

#### Unbind()
Unbinds the Buffer.
```cpp
void VertexBuffer::Unbind();
```

### Create Vertex Buffer Layout
```cpp
VertexBufferLayout layout;
```

### Vertex Buffer Layout Methods

#### GetElements()
Returns a vector with the individual elements.
```cpp
std::vector<VertexBufferElements> VertexBufferLayout::GetElements();
```

#### GetStride()
Returns the stride to the next Vertex.
```cpp
unsigned int VertexBufferLayout::GetStride();
```

#### Push()
Pushes new elements into the layout.
```cpp
void VertexBufferLayout::Push<typename>(unsigned int count);
```

### Create Vertex Array
```cpp
VertexArray va(const VertexBuffer& vb, const VertexBufferLayout& layout);
```
It's also posible to create an empty Vertex Array and bind buffers later.
```cpp
VertexArray va;
```
Or you can create Vertex Array and Vertex Buffer in one go.
```cpp
VertexArray va(const void* data, unsigned int size, const VertexBufferLayout& layout);
```

### Vertex Array Methods

#### AddBuffer()
Binds a Vertex Buffer and a Layout to the Vertex Array.
```cpp
void VertexArray::AddBuffer(const VertexBuffer& vb, const VertexBufferLayout& layout);
```

#### Bind()
Binds the Vertex Array.
```cpp
void VertexArray::Bind();
```

#### Unbind()
Unbinds the Vertex Array.
```cpp
void VertexArray::Unbind();
```
