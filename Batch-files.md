Some batch files are not included in the release package.<br>
If you want to use them, download them from [here](https://github.com/matyalatte/UE4-DDS-Tools/tree/main/bat).

- `1_copy_uasset*.bat`<br>
    Make or clear `./workspace`.<br>
    Then, copy an asset to workspace.

- `2_inject_dds*.bat`<br>
    Inject dds into the asset copied to workspace.<br>
    A new asset will be generated in `./injected`.

- `_export_as_dds*.bat`<br>
    Check the UE version of the asset.<br>

- `_check_version*.bat`<br>
    Export texture assets as dds.<br>

- `_parse*.bat`<br>
    Parse files.<br>
    You can check the format with this batch file.