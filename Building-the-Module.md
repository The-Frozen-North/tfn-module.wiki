Please note that I developed this using Windows, so the instructions will be for that.

## Pre-requisites
You will need [nasher.nim](https://github.com/squattingmonk/nasher.nim) and any of it's requirements before you can build the module by cloning.

## Building
Once you have nasher.nim installed, you can go ahead and clone the repository. Please make sure either your nwn.ini (found in `C:\Users\<USERNAME>\Documents\Neverwinter Nights`) is pointing the override location to this repository's override, or that you replace your override folder with the repo's (not recommended). You can then build it by running `install.bat`, which should compile the module, Alternatively, you can run `nasher install --nssFlags:"-i override"` in your command line/terminal.