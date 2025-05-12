> [!Note]
> This is a manual for GUI users.
> See [here](https://github.com/matyalatte/UE4-DDS-Tools/wiki/Batch-files) if you will use batch files.  

## Extraction

You can extract textures from uassets.  
The steps are as follows.  

1. Run `GUI.exe`.
2. Select `Export` from `Menu`.
3. Drop `.uasset` (or a folder) onto the first textbox.
4. Drop a folder onto the second textbox.
5. Select UE version.
6. Select texture format from `Export as`.
7. Check `no mipmaps` if you don't need mipmaps.
8. Click on the `Export` button.

![export](https://user-images.githubusercontent.com/69258547/167239949-b261df19-90fb-4106-aa17-1facabfb1ffd.png)

> [!Note]
> If a .uasset has multiple textures, they will be exported as multiple files with indices.  
> (e.g. If `image.uasset` has 10 textures, `image.0.tga` ~ `image.9.tga` will be generated.)  

## Injection

You can inject texture files (.dds, .tga, .hdr, etc.)  
The steps are as follows.  

1. Run `GUI.exe`.
2. Drop `.uasset` (or a folder) onto the first textbox.
3. Drop a texture file (or a folder) onto the second textbox.
4. Drop a folder onto the last textbox.
5. Select UE version from the dropdown at the lower left.
6. Check `no mipmaps` if you don't want to use mipmaps.
7. Check `force uncompressed` if you don't want to compress textures.
8. Click on the `Inject` button.

![Inject](https://user-images.githubusercontent.com/69258547/209810160-1bd705af-e2f6-4df4-94be-d9f1b20b12ee.png)

> [!Note]
> If a .uasset has multiple textures, specify the first indexed image as a texture file.  
> (e.g. If you want to inject `image.0.tga` ~ `image.9.tga` to `image.uasset`, drop `image.0.tga` onto the second textbox.)  


## Check Version
You can check which UE versions are the same format as your assets.<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Select `Check version` from `Menu`.
3. Drop `.uexp` onto the textbox.
4. Click on the `Check` button.

![check](https://user-images.githubusercontent.com/69258547/163706653-4532d545-328d-49b3-ad5d-e8505c27eeb5.png)


## Folder Injection

You can use folder paths as arguments.  
UE4-DDS-Tools searches the folders recursively, and run the operations for the found assets.  
See here for the details.  
[Folder Injection · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-tools/wiki/Folder-Injection)

## Command Line Usage

You can use command line to run the tool.  
[Command Line Usage · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-tools/wiki/Command-Line-Usage)

## GUI Customization

`GUI.exe` is a GUI wrapper to execute commands.  
It reads `gui_definition.json` and builds GUI from the definition.  
So, you can easily customize it with notepad to use it for other CLI based tools.  
See here for the details.  
[matyalatte/Simple-Command-Runner: Simple GUI builder to execute commands.](https://github.com/matyalatte/Simple-Command-Runner)

## Run on Unix
You can use UE4-DDS-Tools on macOS and Ubuntu.  
See here for the details.  
[For Unix Systems · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-Tools/wiki/For-Unix-Systems)  

![Ubuntu](https://user-images.githubusercontent.com/69258547/209810751-a7307192-b0b9-4f12-bbc9-af663eb33296.png)
![mac](https://user-images.githubusercontent.com/69258547/209817151-67b43943-a6fb-4271-aadf-a27dfb7aba74.png)