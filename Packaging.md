As of is with Unreal 4.26.1 and Unreal.js, you might need to add some extra files to your packaged Content directory.

You need to copy the Unreal.js Scripts folder to your packaged build
C:\Program Files\Epic Games\UE_4.26\Engine\Plugins\Marketplace\UnrealJS\Content\Scripts

You can do it after packaging, copying that folder to:
WindowsNoEditor\KotlinUnreal\Content\

Or just copy the contents to your Content\Scripts folder inside your project, so those will get copied automatically.

Make sure you have the Scripts folder added to:
Project Settings/Packaging/Additional Non-Assets Directories To Copy


![Informative image](https://github.com/hiperbou/kotlin-unreal/blob/master/Screenshots/additional.jpg)


