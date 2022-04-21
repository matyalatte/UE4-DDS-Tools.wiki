### Setup
To run the batch files, you need to specify the UE4 version of your game.<br>
Open `./src/config.json` with notepad and edit the version.<br>
`4.xx` and `ff7r` are available.<br>
![config.json](https://user-images.githubusercontent.com/69258547/160256947-391f72e1-b7c1-49d2-bdd7-8834c1d6418d.png)<br>
(You can also specify the version with `--version=` option in the batch files. It will overwrite the config.)

### List
Some batch files are not included in the release package.<br>
If you want to use them, download from [here](https://github.com/matyalatte/UE4-DDS-Tools/tree/main/bat).<br>
- `1_copy_uasset*.bat`<br>
    Make or clear `./workspace`.<br>
    Then, copy an asset to workspace.

- `2_inject_dds*.bat`<br>
    Inject dds into the asset copied to workspace.<br>
    A new asset will be generated in `./injected`.

- `_export_as_dds*.bat`<br>
    Export texture assets as dds.<br>


- `_check_version*.bat`<br>
    Check the UE version of the asset.<br>

- `_parse*.bat`<br>
    Parse files.<br>
    You can check the format with this batch file.