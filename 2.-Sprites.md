# Rendering Sprites
### Sprite.LoadContent()
```cs
public static void LoadContent()
{
    Sprite.LoadContent(new string[] 
    {
        "sprite1.png", "sprite2.png"
    });
}
```
With this function, we add sprites to the Sprite Container. Note that you cannot directly affect the Container. <br />
It can only be obtained through `Sprite.GetContainer()`.
### Rendering
To display sprites, we need to instantiate them. Let's create a variable for better control:
```cs
public static Sprite spr1;
```
Now we assign a new sprite to the variable in the `Start()` method:
```cs
spr1 = new Sprite("sprite1.png", new Box(new Vec2(250, 0), -1, -1));
```
Here we specify the filename and create a new collider for the sprite. In it, we specify the sprite position using `Vec2` <br /> (or x and y) and the collider's size. <br />
As you can see, I've assigned a negative size to the collider. This will make its size equal to the size of the sprite.
### Sprite Movement
To move the sprite, we need to change its position through the `Update()` method as follows:
```cs
public static void Update(float deltaTime)
{
    spr1.pos += KeyState.GetInput();
    spr1.Draw();
}
```
`KeyState.GetInput()` returns the axis of the pressed keys W, S, A, D. For example, if the A or S key is pressed, it will return -1, and W or D will return 1, otherwise it will return 0. <br />
At the end there is a Draw() method that updates the position of the sprite and its collider (the box variable).

**_Start the game!_**