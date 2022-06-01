## Is there any way to use installed python with GUI?
Open gui_definition.json and replace `python\\python.exe` with `python`, `python3`, etc.<br>
You can remove the `./python` folder if you installed python in your PC.<br>
But I only tested with python3.9. It may not work for other versions.

## I got `UE4 requires BC6H(unsigned)...`
There are two types of BC6H: `signed` and `unsigned`.<br>
And you should use the `unsigned` format.<br>
See here for the details.<br>
[How to Inject .HDR textures · matyalatte/UE4-DDS-tools Wiki](https://github.com/matyalatte/UE4-DDS-tools/wiki/How-to-Inject-.HDR-textures)

## I got `Mipmaps should have power of 2 as...`
Change its width and height to power of 2.<br>
Or export dds without mipmaps.
