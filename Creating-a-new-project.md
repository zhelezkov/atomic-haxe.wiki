##Step 1: Creating a new project in AtomicEditor.
Open your editor, and click a New Project button, choose an empty project.
Enter name of your project, and choose a path.
![](http://puu.sh/jzSwj/0be7de5b06.png)
##Step 2: Creating a new project with haxe's sources
Locate to your project folder, for me it's `C:\Users\rsred\Documents\AtomicProjects\HaxeWiki`.
Go to the `Resources` folder, and create a new file, call it `build.hxml`.
And add in build.hxml this lines:
```
-js out/main.js
-cp src
-main Main
-lib atomic-haxe
```
`-js out/main.js` - say that it's a js target, out/main.js it doens't really matter, it's just required by compiler

`-cp src` - specify a folder of haxe's source files, we say that it will be `src` folder

`-main Main` - specify a main class

`-lib atomic-haxe` - include atomic-haxe library to the project

Create new folder, and call it `src` <- Here's where your haxe's files will be located.

Create a file `Main.hx`. And write that:
```haxe
class Main {
    public static inline function main() {
        
    }
}
```
The `main` function is your entry point for Atomic application!