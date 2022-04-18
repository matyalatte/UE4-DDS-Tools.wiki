You can inject multiple assets at the same time.

### Method 1. Drop Folders
You can drop folders on the textbox in GUI.<br>
But you need to rename dds images to the same name as the assets you want to mod.<br>
<br>
\* If there are the files have the same name, you can't use this method.<br>

1. Put texture assets you want to mod in a folder.

2. Put dds images you want to inject in another folder.

3. Rename dds images to the same name as the assets.<br>
   e.g. If you want to inject `sample.dds` into `abc.uasset`, `abc.uexp`, and `abc.ubluk`, rename `sample.dds` to `abc.dds`.

4. Run `GUI.exe`.
5. Drop the asset folder onto the first textbox.<br>
6. Drop the dds folder onto the second textbox.<br>
7. Drop a folder onto the last textbox.
8. Select UE4 version from the dropdown at the lower left.
9. Click on the `Inject` button.

### Method 2. Drop .txt
You can specify files in a txt.<br>
You don't need to rename dds but you need to make a file list.

1. Make a file list to specify files.<br>
   The format is as follows.
   ```
   folder path
   uexp
   dds
   uexp
   dds
    :
   ```
   For example,<br>
   if the `.txt` is<br>
   ```
   foo/bar/
   uexp/a.uexp
   dds/d.dds
   test/ppp.uexp
   b/ttt.dds
   ```
   then DDS tool will inject<br>
   `foo/bar/dds/d.dds` into `foo/bar/uexp/a.uexp`<br>
   `foo/bar/b/ttt.dds` into `foo/bar/test/ppp.uexp`<br>

2. Run `GUI.exe`.
3. Drop the `.txt` onto the first textbox.<br>
4. Drop a folder onto the last textbox.
5. Select UE4 version from the dropdown at the lower left.
6. Click on the `Inject` button.