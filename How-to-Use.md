The UE4 DDS Tools has three features.
- Inject any size DDS and any number of mipmaps.
- Export assets as DDS.
- Check the UE versions of assets.

On this page, I will introduce you to how to use them.

## Injection
You can inject dds into uasset.<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Drop `.uasset` onto the first textbox.
3. Drop `.dds` onto the second textbox.
4. Drop a folder onto the last textbox.
5. Select UE4 version from the dropdown at the lower left.
6. Click on the `Inject` button.

![inject](https://user-images.githubusercontent.com/69258547/162618489-eefba300-b40e-4e98-85ea-9694110839a4.png)

## Export as DDS
You can extract texture from uasset as dds.<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Select `Export as dds` from `Menu`.
3. Drop `.uasset` onto the first textbox.
4. Drop a folder onto the second textbox.
5. Select UE4 version from the dropdown at the lower left.
6. Click on the `Export` button.

![export](https://user-images.githubusercontent.com/69258547/163706546-30a54e97-a3e7-4d0e-8c2c-68c88c861514.png)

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