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
![Options](quick-start/importobj1.png)
2. You should see loaded part in your blender viewport
![Options](quick-start/importobj1.png)
3. Set vertices normals for imported model
![Options](quick-start/normals1.png)
4. `Material Properties > Surface` options should look like this
![Options](quick-start/normals2.png)
5. Check texture file to load in `.info` file coresponding to your loaded `.obj` file
6. Convert tex file if necessary
7. Select desired (preferably the largest one) texture and rotate it couterclockwise by 90 degrees
8. Add texture to model
![Options](quick-start/texture1.png)
9. `Material Properties > Surface` options should look like this
![Options](quick-start/texture2.png)
10. Imported part should look like this with `Material Preview`
![Options](quick-start/preview.png)
11. Repeat 1-10 for every other model part that's been extracted
12. Final result after positioning of parts looks like this
![Options](quick-start/final.png)
