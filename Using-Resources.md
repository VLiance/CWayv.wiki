***
From our previous project ["Hello GZE GUI"](https://github.com/VLiance/CWayv/wiki/Create-your-first-graphical-application), we will include some external resources.

***

First we need some file to be read from our application: 
* An image
* A Font

Grab these 2 files and put these in a new folder named **"RcExe"** next to **"Scene.cw"**

![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/HelloRc/Folder.png)

***
Modify **Scene.cw** , add some these import:
***
```haxe
import GZ.Gfx.Clip.Img;
import GZ.File.RcImg;
```

***
In the _**Scene**_ function body, replace the line of our Box creation by an Image instead.
***
```haxe
//oObj = new Box(this, 300,300,  200,200,    5);

//!New Image Object:    X ,Y,       Resource File
oObj = new Img(this, 400.0, 300.0, "Exe|Rc/Tf.png");
```


Here a resource object is created from a this path: **"Exe|Rc/Tf.png"**. Before the pipe delimiter **'|'**, it's the resource location. **"Exe"** means that the resource is **relative** to our **executable path**. 


![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/HelloRc/ImgCreation.png)

***
### [TODO >>](https://github.com/VLiance/CWayv/wiki/TODO)
#### [<< Create your first graphical application](https://github.com/VLiance/CWayv/wiki/Create-your-first-graphical-application)
***


 
