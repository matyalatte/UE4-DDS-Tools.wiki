You can use the tool on MacOS (10.15 or later) and Ubuntu (20.04 or later).  
The steps are as follows.  

## 1. Download the git repository

Download the git repository as a zip file. (Code -> Local -> Dowload ZIP)  
And unzip it.  
![zip](https://user-images.githubusercontent.com/69258547/209812418-6b6f6447-5311-41c5-b149-1a963b0e0bd5.png)

## 2. Remove unnecessary files

Open `UE4-DDS-Tools-main`.  
Then, remove `.github`, `bat`, `external`, `.gitignore`, `.gitmodules`, and `gui_definition.json`.  

## 3. Rename .json file

Rename `gui_definition_unix.json` to `gui_definition.json`.  
The json file is the gui definition for unix builds.  

## 4. Download Simple Command Runner

Download `SimpleCommandRunner-v0.2.1-*.tar.bz2` from [here](https://github.com/matyalatte/Simple-Command-Runner/releases/tag/v0.2.1).  
Then, copy the executable (`SimpleCommandRunner`) to `UE4-DDS-Tools-main`  

## 5. Allow executing file as program (for Ubuntu)

If you are using Ubuntu, you should check `Allow executing file as program`. (Properties->Permissions->Execute)  
![CloudNotDisplay](https://user-images.githubusercontent.com/69258547/189526464-cd62887b-62b1-4071-ae38-a7ab73600bbf.png)  

## 6. Download Texconv

Download `TexconvCustomDLL-v0.2.1-*.tar.bz2` from [here](https://github.com/matyalatte/Texconv-Custom-DLL/releases/tag/v0.2.1).  
Then, copy the shared library (`libtexconv.*`) to `UE4-DDS-Tools-main\src`.  

## 7. Done!

Run `SimpleCommandRunner`.  
It'll show the same GUI as the Windows version.  
![Ubuntu](https://user-images.githubusercontent.com/69258547/209810751-a7307192-b0b9-4f12-bbc9-af663eb33296.png)
