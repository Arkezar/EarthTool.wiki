## Prerequisites
* [NET Core 5.0 Runtime x86](https://dotnet.microsoft.com/download/dotnet/current/runtime)

## Installation
Just grab current [release](https://github.com/Arkezar/EarthTool/releases)

## Basic usage
Execute `EarthTool.exe` from command line or PowerShell and it should display available options
![Options](quick-start/options.png)

### Extract wd archive
Execute `EarthTool.exe wd <filepath>` and WD archive will be extracted to subfolder in filepath directory.
![Options](quick-start/wdextraction.png)

### Convert tex to png
Execute `EarthTool.exe tex <filepath>` and TEX file will be extracted and converted to PNG in subfolder to filepath directory.
![Options](quick-start/texconvert.png)

### Convert mesh to wavefront
Execute `EarthTool.exe msh <filepath>` and MSH file will be extracted and converted to OBJ in subfolder to filepath directory.
![Options](quick-start/mshconvert.png)

## Load model to Blender
1. Import converted `.obj` file to blender
![Options](quick-start/mshconvert.png)
2.
