Nebulator includes an emulation of a subset of Processing functions. The following sections list the
supported elements in roughly the same format as the original reference:
[Processing API](https://processing.org/reference/).  

Note that a lot of these have not been properly tested. Eventually there should be a
full unit tester project.

# Porting Processing Scripts
(TODO Maybe automagically fix some of these?)  
It should be fairly easy to port simple Processing scripts, with these caveats:
- Float inits need to be either `1.23f` or `44`. Values like `3.8` won't work as the .NET default is double.
- boolean becomes bool.
- Overridden functions like `void setup()` become `public override void setup()`.
- The `color` type is now `PColor` to avoid collision with the function of the same name.
- `mousePressed` is now `mousePressedP`.
- `mouseWheel()` is different - instead of a `MouseEvent` param there is a `mouseWheelValue` property.
- frameRate(int rate) is now included in frameRate setter.
- New properties `alt`, `ctrl`, `shift` which can be used with `key` value instead of deciphering keyCode. keyTyped() is not implemented.
- Lots of unimplemented functions and properties. If it's not below, it isn't there.


# Constants
```c#
// Math
float QUARTER_PI
float HALF_PI
float PI
float TWO_PI
float TAU

// Mouse buttons
int LEFT
int RIGHT
int CENTER

// Arc styles
int OPEN
int CHORD
int PIE

// Alignment
int BASELINE
int TOP
int BOTTOM

// Drawing defs
int CORNER
int CORNERS
int RADIUS
int SQUARE
int ROUND
int PROJECT
int MITER
int BEVEL

// Color mode
int RGB
int HSB

// Cursor types
int ARROW
int CROSS
int TEXT
int WAIT
int HAND
int MOVE

```

# Objects
## PColor (was color)
```c#
PColor(int r, int g, int b)
PColor(int r, int g, int b, int alpha)
PColor(string hex)
PColor(int gray)
PColor(int gray, int alpha)

// Added for Nebulator:
Color NativeColor
PColor(Color native)
```

## PImage
```c#
int width
int height
PImage(string fname)
Bitmap image()
PColor getPixel(int x, int y)
PImage getSubImage(int x, int y, int width, int height)
void setArea(int x, int y, PColor color)
void setArea(int x, int y, PImage img)
void resize(int width, int height)

// Added for Nebulator:
PImage(Bitmap bm)
```

## PFont
```c#
PFont(string name, int size)

// Added for Nebulator:
Font NativeFont
```


# Structure
Function overrides
```c#
virtual void setup()
virtual void draw()
```

# Environment 
Script properties
```c#
int frameCount
int height
int width
void noSmooth()
void smooth()
void smooth(int level)
```

# Data
```c#
int @int(float val)
```

# Shape - 2D Primitives
```c#
void arc(float x1, float y1, float x2, float y2, float angle1, float angle2, int style)
void arc(float x1, float y1, float x2, float y2, float angle1, float angle2)
void ellipse(float x1, float y1, float width, float height)
void line(float x1, float y1, float x2, float y2)
void point(int x, int y)
void quad(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4)
void rect(float x1, float y1, float w, float h)
void triangle(float x1, float y1, float x2, float y2, float x3, float y3)
```

# Shape - Curves
```c#
void bezier(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4)
void curve(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4)
```


# Shape - Attributes
```c#
void strokeCap(int style)
void strokeJoin(int style)
void strokeWeight(int width)
```

# Input - Mouse
Script properties
```c#
bool mousePressed
int mouseButton
int mouseWheelValue
int mouseX
int mouseY
int pMouseX
int pMouseY
```

Function overrides
```c#
virtual void mouseClicked()
virtual void mouseDragged()
virtual void mouseMoved()
virtual void mousePressedEvt()
virtual void mouseReleased()
virtual void mouseWheel()
```

# Input - Keyboard
Script properties
```c#
char key
int keyCode
```

New properties added:
```c#
bool alt
bool ctrl
bool shift
```

Function overrides
```c#
virtual void keyPressed()
virtual void keyReleased()
```

# Output - Text Area
```c#
void print(object[] vars)
void println(object[] vars)
```

# Transform 
```c#
void popMatrix()
void pushMatrix()
void rotate(float angle)
void scale(float sc)
void scale(float scx, float scy)
void translate(float dx, float dy)
```

# Color - Setting
```c#
void background(int r, int g, int b, int a)
void background(int r, int g, int b)
void background(int gray)
void background(int gray, int a)
void background(PColor pcolor)
void background(string pcolor)
void background(string pcolor, int alpha)
void background(PImage img)
void fill(int r, int g, int b)
void fill(int r, int g, int b, int a)
void fill(int gray)
void fill(int gray, int a)
void fill(PColor pcolor)
void fill(PColor pcolor, int a)
void fill(string scolor)
void fill(string scolor, int a)
void noFill()
void noStroke()
void stroke(int r, int g, int b, int a)
void stroke(int r, int g, int b)
void stroke(int gray)
void stroke(int gray, int a)
void stroke(PColor pcolor)
void stroke(PColor pcolor, int a)
void stroke(string scolor)
void stroke(string scolor, int a)
```

# Color - Creating & Reading
```c#
PColor color(int r, int g, int b)
PColor color(int gray)
```

# Image - Loading & Displaying
```c#
void image(PImage img, float x, float y)
void image(PImage img, float x1, float y1, float x2, float y2)
PImage loadImage(string filename)
```

# Image - Pixels
```c#
PImage get(int x, int y, int width, int height)
PColor get(int x, int y)
void set(int x, int y, PColor pcolor)
void set(int x, int y, PImage src)
```

# Typography - Loading & Displaying
```c#
PFont createFont(string name, int size)
void text(string s, float x, float y)
```

# Typography - Attributes
```c#
void textSize(int pts)
int textWidth(string s)
```

# Math - Calculation
```c#
int abs(int val)
float abs(float val)
int ceil(float val)
float constrain(float val, float min, float max)
int constrain(int val, int min, int max)
float dist(float x1, float y1, float x2, float y2)
float dist(float x1, float y1, float z1, float x2, float y2, float z2)
float exp(float exponent)
int floor(float val)
float lerp(float start, float stop, float amt)
float log(float val)
float mag(float x, float y)
float mag(float x, float y, float z)
float map(float val, float start1, float stop1, float start2, float stop2)
float max(float[] vals)
int max(int[] vals)
float min(float[] vals)
int min(int[] vals)
float norm(float val, float start, float stop)
float pow(float val, float exponent)
int round(float val)
float sq(float val)
float sqrt(float val)
int truncate(float val)
```

# Math - Trigonometry
```c#
float acos(float val)
float asin(float val)
float atan(float val)
float atan2(float y, float x)
float cos(float angle)
float degrees(float rad)
float radians(float degrees)
float sin(float angle)
float tan(float angle)
```

# Math - Random
```c#
float random(float max)
float random(float min, float max)
float randomGaussian()
void randomSeed(int seed)
```
