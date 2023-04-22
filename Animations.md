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