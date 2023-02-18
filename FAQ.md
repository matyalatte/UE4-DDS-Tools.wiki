## Is it possible to use installed python with GUI?

Open gui_definition.json and replace `python\\python.exe` with `python`, `python3`, etc.<br>
You can remove the `./python` folder if you installed python in your PC.<br>
But I only tested with python3.9. It may not work with other versions.

> At least, the tool will use type hints.  
> It's a feature added at version 3.5.

## Got `Mipmaps should have power of 2 as...`

Change its width and height to power of 2.<br>
Or export dds without mipmaps.

## I can mod textures just by swapping their DDS data. But this tool seems to do more complicated things.

The binary replacement will work in some cases.  
But in general, texture modding requires more complicated steps.  
Because DDS files are not embedded into the assets as they are.  
In the asset files, their DDS binaries are divided into some pieces.  
And they require metadata editing if you want to change DXGI formats, resolutions, etc.  
