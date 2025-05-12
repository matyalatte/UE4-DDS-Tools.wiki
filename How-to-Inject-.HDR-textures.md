> [!Warning]
> This is an old method. The tool supports `.hdr` now!  


UE4 uses `BC6Hu` (not `BC6Hs`!) as the format for HDR textures.<br>
But most texture tools do not support it.<br>
The only confirmed method is the one introduced here.<br>

### 0. Requirements
- [Photoshop](https://www.adobe.com/products/photoshop.html)
- [texconv](https://github.com/microsoft/DirectXTex/wiki/Texconv)

\* We can't use other texture tools. I haven't test all tools, but at least, GIMP and Paint.net won't work.<br>

### 1. Edit `.hdr`
Edit `.hdr` with Photoshop.<br>
<br>
\* I don't have PS, so can't explain how to edit.<br>

### 2. Make a Batch File for texconv
We will convert `.hdr` to `BC6Hu` with texconv.<br>
But it doesn't support GUI.<br>
So, we need to make a batch file to run it first.<br>
<br>
Copy the text below and save as `to_BC6Hu.bat` with notepad.

```
@echo off

@if "%~1"=="" goto skip

@pushd %~dp0
texconv.exe -f BC6H_UF16 -y "%~1"
@popd

pause
:skip
```

Then, put the `.bat` into the same directory as `texconv.exe`.<br>
![texconv](https://user-images.githubusercontent.com/69258547/158709965-b09cde5c-ce31-4b3c-a285-69835be17ab6.png)

### 3. Convert `.hdr` to `BC6Hu`
Drop `.hdr` onto `to_BC6Hu.bat`.<br>
BC6Hu texture (`.dds`) will be generated.<br>

### 4. Inject `.dds`
Inject the `.dds` with my DDS tool.<br>
We won't get warnings about the format.