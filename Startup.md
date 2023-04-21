# Get Started
Before you start, make sure that the Output Project Type is Windows Application and WPF is enabled: Project > Properties > Application.
# Program.cs
### Let's analyze the code
```cs
using GF2D.Core;
using GF2D;

namespace Example
{
    public class Program
    {
        [STAThread]
        public static void Main()
        {
            GameState.main = typeof(Example); // Main class

            var game = new Game();
            game.ShowDialog();
        }
    }
}
```
### 1. Entry point
```cs 
GameState.main = typeof(Example);
```
You can replace `Example` with your own class.
### 2. Game window
```cs
var game = new Game();
game.ShowDialog();
```
Now we create our window and make sure that our game does not close immediately.
### 3. Game title
```cs
GameState.title = "Example Game";
```
Now you can change the game title. <br />
**_NOTE!_** It is recommended to change `GameState` settings before declaring a game variable, otherwise, the game will not see any changes. <br />
<br />
_**Start the game!**_