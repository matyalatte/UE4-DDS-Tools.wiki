The UE4 DDS Tools has three features.
- Inject textures into assets.
- Extract textures from assets.
- Check the UE versions of assets.

On this page, I will introduce you to how to use them.

## Injection
You can inject texture files (.dds, .tga, .hdr, etc.)<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Drop `.uasset` onto the first textbox.
3. Drop a texture file onto the second textbox.
4. Drop a folder onto the last textbox.
5. Select UE4 version from the dropdown at the lower left.
6. Check `no mipmaps` if you don't want to use mipmaps.
7. Click on the `Inject` button.

![inject](https://user-images.githubusercontent.com/69258547/167239810-f64d61ae-fa19-478a-9e89-b10f03c6a5f7.png)

## Extraction
You can extract texture from uasset as dds.<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Select `Export` from `Menu`.
3. Drop `.uasset` onto the first textbox.
4. Drop a folder onto the second textbox.
5. Select UE4 version.
6. Select texture format from `Export as`.
7. Check `no mipmaps` if you don't need mipmaps.
8. Click on the `Export` button.

![export](https://user-images.githubusercontent.com/69258547/167239949-b261df19-90fb-4106-aa17-1facabfb1ffd.png)

## Check Version
You can check which versions are the same format as your assets.<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Select `Check version` from `Menu`.
3. Drop `.uexp` onto the textbox.
4. Click on the `Check` button.

![check](https://user-images.githubusercontent.com/69258547/163706653-4532d545-328d-49b3-ad5d-e8505c27eeb5.png)


## Advanced Usage
You can inject multiple assets at the same time.<br>
See here for the details.<br>
[Advanced Usage · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-tools/wiki/Advanced-Usage)

## Command Line Usage
You can use command line to run the tool.<br>
[Command Line Usage · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-tools/wiki/Command-Line-Usage)

## Batch Files
There are some batch files to run the tool via command line.
Here is the list of batch files.<br>
[Batch files · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-Tools/wiki/Batch-files)