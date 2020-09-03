Please note that I developed this using Windows 10, so the instructions and batch file will be for that.

## Pre-requisites
You will need Docker to run the .bat files to pack or unpack the mods as well as run the server. [Get it here](https://www.docker.com/products/docker-desktop). There are .bat files that will pack/unpack the module files using Nasher.

Alternatively, you can install and use [nasher.nim](https://github.com/squattingmonk/nasher.nim) to build the .mod file yourself.

## Building
Building the module is relatively simple - just run `nasher_install.bat`. This will be located in the root of your repository. You can access it in GitHub Desktop by going to `Repository > Show in Explorer`.

![](https://i.imgur.com/i6JimGa.png)

Running the batch file will create the mod file which is located at `modules/and_the_Wailing_Death.mod` in the root of the repo that was cloned, as well as it's associated mod folder.

![](https://i.imgur.com/bWs857c.png)

Afterwards, open it in the toolset and select Build > Build Module (with scripts checked), otherwise the module will not run as not all the scripts are compiled.

If you run into any issues, please hop into [Discord](https://discord.gg/qKqRUDZ) and I will help.