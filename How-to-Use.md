## Injection
You can inject dds into uasset.<br>
The steps are as follows.
1. Run `GUI.exe`.
2. Drop `.uexp` onto the first textbox.
3. Drop `.dds` onto the second textbox.
4. Drop a folder onto the last textbox.
5. Select UE4 version from the dropdown at the lower left.
6. Click on the `Inject` button.

![inject](https://user-images.githubusercontent.com/69258547/162618489-eefba300-b40e-4e98-85ea-9694110839a4.png)

## Export as dds
You can extract texture from uasset as dds.<br>
The steps are as follows.
1. Open `./src/config.json` with notepad and edit the version.<br>
![config.json](https://user-images.githubusercontent.com/69258547/160256947-391f72e1-b7c1-49d2-bdd7-8834c1d6418d.png)
2. Drop `.uexp` onto `_export_as_dds*.bat`.
3. A new dds file will be generated in `./exported`.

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