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

But we don't have this file after our executable is generated in the "_out" folder
***
Edit the make file _**Make_For_Windows.cwMake**_ to add the resources in the final directory. Add this command just before the link stage
***
```diff
>
;We copy the resources to the final output directory (To be accessible from the application)
-#Copy src_(Demo)/RcExe _out/{_sPlatform}_{_sOpt}/Rc/
>
;Take all object file in the output folder and link them to make a binary
...
```

## [Try it HERE](https://vliance.github.io/CWayv/WebGL/BoxAnimated/App.html)
![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/HelloRc/ImgCreation.png)
***

The complete project is [here](https://github.com/cwc-gze/GZE_HelloRc)

***
### [TODO >>](https://github.com/VLiance/CWayv/wiki/TODO)
#### [<< Create your first graphical application](https://github.com/VLiance/CWayv/wiki/Create-your-first-graphical-application)
***


 
