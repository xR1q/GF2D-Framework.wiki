# Multiple files
```cs
private static readonly string[] content = { "sprite1.dat", "sprite2.dat", "sprite3.dat", "sprite4.dat" };

public static void LoadContent()
{
    Sprite.LoadContent(content);
}
```
If the original format of your file was .png, .jpg or other image formats, you can change it to any other format.
### Anim struct
Now we need to configure our animation using `Anim` struct in the `Start()` method:
```cs
Anim anim1 = new()
{
    duration = 4,
    speed = 1,
    loop = true,
    contentNames = content
};
```
Now we can play our animation like this:
```cs
new Animation(anim1, "yourAnimName", true, spr1).Play();
```
Or by name:
```cs
new Animation(anim1, "yourAnimName", true, spr1);
Animation.GetContainer()["yourAnimName"].Play();
```
# SpriteSheet
```cs
SpriteSheet sheet1 = new()
{
    width = 250,
    height = 250,
}; 
            
spr1 = new Sprite("wizard_Idle.png", new Box(new Vec2(250, -100), -1, -1), sheet1);
spr1.SetScale(3, 3);

Anim anim1 = new()
{
    duration = 2,
    speed = 1,
    loop = true,
    spriteSheet = spr1.spriteSheet,
};

new Animation(anim1, "wizard_Idle", false, spr1).Play();
```
In `SpriteSheet` struct we specify the size of one frame. When creating a sprite, we also need to specify a spritesheet. Then, in the animation, we use the `spriteSheet` field instead of `contentNames` and specify the corresponding variable in the `Sprite` class. That's it! <br />
![](https://im2.ezgif.com/tmp/ezgif-2-973ec7cc90.gif)