To get started, you should include the JavaEngine package in the build path for your project. This tutorial assumes you know how to accomplish this.

For the most basic game you can create, you just need to create the game, and run it like this:
```Java
import engine.main.*;

public class Example{
   public static void main(String[] args){
      JavaEngine exampleGame = new JavaEngine("example");
      exampleGame.start();
   }
}
```
It's not much, just a black screen of a default 600 x 800, but it is running.

The engine works by running through a GameScript interface you can create. To do more than create a black screen, you need to make a script to do it. Lets make one now to set up the basics:
```Java
import engine.main.*;

public class Script implements GameScript{
   public void preInit(){

   }

   public void init(){

   }

   public void update(){

   }

   public void render(Graphics g){

   }

   public void onExit(){

   }
}
```
Alright then, this is a script that does nothing. So what are all the parts?

The preInit() method is called once the game's start method is called, but before the game screen itself is created. This is the place to set up all the options and such, like the size of the game, fps, whether you want to output performance to the console, etc.

The init() method is called on the first frame of the game. This is a good place do whatever you need to do that requires the game engine to be working properly.

The update() method is called once per frame, and is the driving force behind the game. This is where the magic happens.

The render() method is called once per frame, and allows the script to draw directly to the screen. It is an option, but I highly recommend not using it.

The onExit() method is called when the game is closing down, either because the player clicked the x at the top right of the screen, or via code somewhere in your game.

Most JavaEngine methods are static, so you can call them wherever in your code.

In the engine, there is a difference between game size and screen size. The x position of 50, for example, would be 1/2 of the way to the right on a 100 wide game, and will appear that way on screen, whether the screen is 100 in width or 800 in width. For now, we will set the game size to be 100 x 100, and the screen size to be 600 x 600.
```Java
public void preInit(){
   JavaEngine.getCurrentInstance().setGameSize(100, 100);
   JavaEngine.getCurrentInstance().setScreenSize(600, 600);
}
```
Note that due to forgetfulness on my part, setGameSize() and setScreenSize() are I believe the only non-static methods for JavaEngine.

Now we just need to add it to the game! Lets go back to the example driver and do that now:
```Java
public class ExampleGame{
   public static void main(String[] args){
      JavaEngine game = new JavaEngine("Example");
      game.addGameScript(new Script());
      game.start();
   }
}
```
Go ahead and run it, and it is still a black screen. It has changed shape however, and the screen is now 600 x 600.

This concludes the first tutorial. To view more tutorials, head back to the [tutorials](https://github.com/TheStrategistNS/MyGameEngine/wiki/Tutorials) page.