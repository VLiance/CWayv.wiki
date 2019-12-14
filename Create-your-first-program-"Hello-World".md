Here is the structure of our first program that we will create:

![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/HelloWorldTreeView_4.png)


In a text editor, make a file with these build instructions:

```diff
;First, set a Toolchain, (VLianceTool/LibRT) is the default one
-{_wToolchain}= VLianceTool/LibRT
>
;Compile C~ to C++, We specify the Entry Point file of a CWayv program to build, 
; we choose to output C++ object files to a array Files List (aCwObj) with the directive #Obj
-L src_(Demo)/ -e src_(Demo)/MainEntry.cw -o obj/cw/ -#Obj=>{aCwObj}
>
;Compile the Files List and use the Toolchain C++ compiler to get obj file
-c {aCwObj} -o obj/cpp_{_sPlatform}_{_sOpt}/cwObj/ -I obj/cw/
>
;Build GZE Library, which  as is own cwc Makefile
-#Build VLiance/GZE/v1.0 -#To obj/cpp_{_sPlatform}_{_sOpt}/GZE/LibGZE/ -I obj/cw/
>
;Take all object file in the output folder and link them to make a binary
; with a file extension  depending on the chosen platform (wildcard: .*)
-o obj/cpp_{_sPlatform}_{_sOpt}/ -#To _out/{_sPlatform}_{_sOpt}/App.*
>
;Launch the resulted binary with default parameter
-#Run
````
Then save this to a file with the extension .cwMake (e.g. **HelloWorld.cwMake**)

This is a list of sequential instructions to build your project. 

Each instruction is like a **standard compiler command line**, usually see in C++ compiler like GCC, Clang, but with some important additions: building files by folder, using variables, looking for modified files and its dependencies and some directives.

See the [Cwc Wiki](https://github.com/VLiance/Cwc/wiki) to get more information on those instructions

***
#### Now we need to specify our  _Lib Folder_ and our _C~ Entry Point_.
***
Each C~ projets is considered as a **Library Module**, this modularity allows to plug & play any project easily.

So first thing to do is to make a folder with our Lib Name, here in the cwMake we see "src_(Demo)":
`-L src_(Demo)/ -e src_(Demo)/MainEntry.cw `

*  **-L** Specify the folder lib and in parenthesis his name, here we put "Demo"
*  **-e** Specify the entry point file. Any dependent file from this one will be automatically builded

Then we can create our first C~ file with a text editor "MainEntry.cw" in the "src_(Demo)" folder

Inside we can create our first class like this:
```haxe
import GZ.EntryPoint;

public class MainEntry extends EntryPoint {

	public function MainEntry():Int {

		Debug.fTrace("Hello GZE!");
		
		return 0;
	}
	
}
```
Your app need to know where to begin, so the you need to extends the "EntryPoint" class.

Now you can double click on the **HelloWorld.cwMake** and
[Cwc](https://github.com/VLiance/Cwc) will get all the required lib and toolchain for you, build all the files and run your first app.

![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/AutoDownload.PNG)

Because our app have no graphical interface, for now, only a textual output will be shown in the Cwc Console:

![](https://github.com/VLiance/CWayv/blob/master/wiki_rc/HelloWorld_Result.png)

## That's all!

The complete project is [here](https://github.com/cwc-gze/GZE_HelloWorld)

***
### [Create your first graphical application >>](https://github.com/VLiance/CWayv/wiki/Create-your-first-program-%22Hello-World%22)
#### [<< Getting started)](https://github.com/VLiance/CWayv/wiki/Getting-started) 
***



