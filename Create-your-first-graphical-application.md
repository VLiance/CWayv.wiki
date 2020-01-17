From our previous project ["Hello World"](https://github.com/VLiance/CWayv/wiki/Create-your-first-program-%22Hello-World%22), we will build a portable GUI.

***

First we want to create an **Interface ** to show our graphics. Interface depends on platform, but it most likely a Window.

Generally, we don't want that our Interface **block** execution of the rest our application. So here come the **Threading concept**.

In **C~**, **Threads** are created by design. So a Class can be a **Thread by itself**, and thus eliminate most of the multithreading problem. So we do not face problems like **Datarace** because our class will be isolated. But not completely, we also want to be able to communicate with other thread.

***
Now the code

First we import the required Class. We need **ThreadExt**, an external view of a thread class. Also our Class interface that we will create named **"MainInterface"**

```haxe
import GZ.Base.Thread.ThreadExt;
import Demo.MainInterface;
```
_Note: import never have relative path to easily change a file location_

