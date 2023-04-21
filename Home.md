# Get Started
Before you start, make sure that the Output Project Type is Windows Application and WPF is enabled: Project > Properties > Application.
# Example.cs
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