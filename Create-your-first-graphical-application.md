***
From our previous project ["Hello World"](https://github.com/VLiance/CWayv/wiki/Create-your-first-program-%22Hello-World%22), we will build a portable GUI.

***

First we want to create an **Interface** to show our graphics. Interface depends on platform, but it most likely a Window.

Generally, we don't want that our Interface **block** execution from the rest of our application. So here come the **Threading concept**.

In **C~**, **Threads** are created by design. So a Class can be a **Thread by itself**, and thus eliminate most of the multithreading problem. Thereby we do not face problems like **Datarace**, because our class will be isolated. But not completely, we also want to be able to communicate with other threads.

***
_Now the code_ -> Editing **MainEntry.cw**
***

First we import the required Class. We need **ThreadExt**, an external view of a thread class. Also our Class interface that we will create, named **"MainInterface"**

```haxe
import GZ.Base.Thread.ThreadExt;
import Demo.MainInterface;
```
_Note: **import** never have relative path to easily be able to change a file location and reduce refactoring_

Next in the Class Body, we create a variable ThreadExt and a new Class 

```haxe
public class MainEntry extends EntryPoint {

	public var oThread: ThreadExt; //Object Variable of our Class

	public function MainEntry():Int {

		Debug.fTrace("Hello GZE!");
		
		oThread = new MainInterface(); //Create our Class Interface
		
		return 1; //We return "1" (true) to continue execution
	}
	
}
```

***
_Now our **MainInterface**_ -> Create a new file **MainEntry.cw**  next to **MainEntry.cw**.
***

Inside we can put this code:
```haxe
import GZ.Sys.ThreadItf;

public thread<ThreadItf> MainInterface extends Interface {
	
	public function MainInterface( _oThreadItf : ThreadItf ):Void {
	
		//!New thread started, this and subclass are isolated for thread safety
		
		//!Select rendering on GPU on CPU
		bGpuDraw = false;
		
		//Extends Class Parameters
		Interface(_oThreadItf, "GroundZero", 800, 600);

		//Create a new windows interface
		fCreateInterface();
	}

	override public function fWinStart():Void {
		
		Debug.fPass(" ---- My First GZE Graphical Window ----");
	}
	
}	
```
**Result:**

![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/FirstWindow.png)
***