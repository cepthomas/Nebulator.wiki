
It should be fairly easy to port simple Processing scripts using this guidance:
- `import` is not supported. If you have multiple files, you can probably use `include`.
- Floats need to be like `1.23f` or `44`. Values like `3.8` won't work as the .NET default is double.
- Change `boolean` type to `bool`.
- Array length etc to Length. Also indexing like [][] needs to be [,].
- Change overridden functions like `void setup()` to `public override void setup()`.
- Functions with the same name as intrinsic types need `@` e.g. `@int()`.
- `mouseWheel()` is different - instead of a `MouseEvent` param there is a `mouseWheelValue` property.
- `mousePressed` and `keyPressed` properties are now `mousePressedP` and `keyPressedP` because of conflict with functions of the same name.
- text() doesn't support wrapping (for now).
- polygon drawing is simple: open/closed, filled/unfilled, x/y vertexes.
- print() is not implemented - use println() instead.
- Object instantiations need `new` e.g. `color alive = new color(0, 200, 0);`
- Windows steals TAB, RETURN, ESC, and the arrow keys so currently these are not implemented in keyboard input handling.
