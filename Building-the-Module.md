Please note that I developed this using Windows, so the instructions will be for that.

## Pre-requisites
You will need [nasher.nim](https://github.com/squattingmonk/nasher.nim) and all of it's requirements before you can build the module fresh from a clone.

## Building
Once you have nasher.nim installed, you can go ahead and clone the repository. 

Before continuing, please make sure either your nwn.ini (found in `C:\Users\<USERNAME>\Documents\Neverwinter Nights`) is pointing the override location to this repository's override, or that you replace your override folder with the repo's (not recommended, back it up first). Otherwise it won't be able to detect Shadooow's Community Patch scripts and be unable to compile.

**This step is absolutely essential because it contains .2das, script sources, palette changes, and other things that are critical to the module.**

You can then build it by running `install.bat`, which should compile the module. 

Alternatively, you can run `nasher install --nssFlags:"-i override"` in your command line/terminal.

If the scripts do not compile, just make sure that the override is either linked in nwn.ini or that you replaced the override folder with this repo's override. Then you can open it in the toolset and select Build > Build Module (with scripts checked)

If you run into any issues, please hop into [Discord](https://discord.gg/qKqRUDZ) and I will help.