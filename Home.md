ge2d - game engine 2d
ge2d API
---------------------------------------------------------
class App - main class in ge2d
var app = new App();
app.width = width of canvas
app.height = height of canvas
---------------------------------------------------------
app.Game.speaker.setLang(lang); - set language of speaker
app.Game.speaker.speak(text); - speak text
---------------------------------------------------------
app.Game - class for control game
app.Game.loopFPS(FPS for game loop);
app.Game.loop(loop function);
app.Game.loopStop(); - stop game loop
app.display.BoxCollider(rect1, rect2); - use for get collisions between shapes
---------------------------------------------------------
app.Game.Rect(x,y, w, h, [fc, sc]); - make rect object
Rect.move(dx, dy); - move shape by dx, dy
---------------------------------------------------------
app.Game.Image(x,y,[w,h],src); - make image object
Image.move(dx, dy); - move shape by dx, dy
---------------------------------------------------------
app.Game.Circle(x,y,r,[fc, sc]); - make circle object
Circle.move(dx, dy); - move shape by dx, dy
---------------------------------------------------------
app.display - class for working with display, layers and canvas
app.display.draw(shape); - draw shape
app.display.clear(); - clear canvas
app.display.background(background color); - set background color
app.display.backgroundImage(img); - set background image
----------------------------------------------------------
app.Game.Audio(file,[repeat play]); - audio class
Audio.play(); - play audio file (only mp3)
----------------------------------------------------------
app.Game.Keyboard; - keyboard class
app.Game.Keyboard.downKey(); - return key name
app.Game.Keyboard.upKey(); - return key name
----------------------------------------------------------
app.Game.Camera - camera class
app.Game.Camera.setView(object); - set postion to object
app.Game.Camera.move(dx, dy); - move camera by dx and dy
----------------------------------------------------------
app.Game.Mouse = mouse class
app.Game.Mouse.xPos() - return mouse x
app.Game.Mouse.yPos() - return mouse y
app.Game.Mouse.down() - return down button
----------------------------------------------------------
app.Game.Touch = touch class
app.Game.Touch.xPos() - return Touch x
app.Game.Touch.yPos() - return Touch y
app.Game.Touch.down() - return 1 or 0 (1 - touch down; 0 - touch no down)
----------------------------------------------------------