The tool will use python scripts.<br>
So you can use them with command line.

```
python\python.exe src\main.py file [texture] [options]
```
- `file`: Input file. The following formats are available.
  - `.uasset`: Texture asset file. It will work in the same way if you put `.uexp` or `.ubulk`.
  - `.dds`: DDS file.
  - `.txt`: File list for [the advanced usage](https://github.com/matyalatte/UE4-DDS-Tools/wiki/Advanced-Usage)
  - folder: You can also input a folder for [the advanced usage](https://github.com/matyalatte/UE4-DDS-Tools/wiki/Advanced-Usage)
- `texture`: Texture file (dds, tga, hdr, etc.). 
   If you specified 2 files for main.py, it will run injection with them no matter which mode you specify.
- `--mode=*`: The following modes are available.
  - `copy_uasset`: Copy uasset to workspace. The copied assets will be used for inject mode.
  - `inject`: Inject dds into the assets in workspace.
  - `export`: Extract dds from the asset.
  - `check`: Check the UE version of the asset
  - `parse`: Just parse files.
  - `valid`: Check if the tool can handle the asset correctly.
  - `remove_mipmaps`: Make the asset no mipmaps.
- `--save_folder=*`: Output path
- `--version=*`: UE4 version. 4.xx and ff7r are available.
- `--export_as=*`: Texture format. dds, tga, bmp, jpg, png are available.
- `--no_mipmaps`: Make output files no mipmap textures.

## Example
```
python/python.exe src/main.py color.uasset newcolor.dds --save_folder=./injected --verison=4.27
```
This command will inject `newcolor.dds` into `color.uasset` extracted from a UE4.27 game. Then, save the injected asset in `./injected`.<br>