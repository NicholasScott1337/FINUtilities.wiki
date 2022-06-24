# Thanks for checking out Requiry!

Requiry is a simple solution to using `require` in FicsIt-Networks that propagates itself down the chain of files to provide absolute or relative `require` functionality as expected. It originally started as a part of a larger BOOT system but I figured it was handy enough to drop into any starter script. 

# Getting Started
If you don't mind the small delay on start I recommend installing an Internet Card and pulling the 2 functions from the raw link [/main/requiry.lua](https://raw.githubusercontent.com/NicholasScott1337/FINUtilities/main/requiry.lua) like follows:
```lua
local ic = computer.getPCIDevices(findClass("FINInternetCard"))[1]
local request = ic:request("https://raw.githubusercontent.com/NicholasScott1337/FINUtilities/main/requiry.lua", "GET", "")
load(table.pack(request:await())[2])()
```
Alternatively you can just copy the 2 functions from the raw link above and paste them at the top of your script.

This will be referred to as the **source-script** going forward; It's important to note the difference from the **source-script** and any scripts ran using `require` as the **source-script** has less functionality.

*Within* the **source-script** you only have access to `require(string[, bool])`

## Filesystem
After installing [/main/requiry.lua](https://raw.githubusercontent.com/NicholasScott1337/FINUtilities/main/requiry.lua) we should initialize our filesystem in our **source-script** so we can require a script from the hard-drive.
```lua
filesystem.initFileSystem("/dev") -- Init as /dev/
filesystem.mount("/dev/"..filesystem.childs("/dev")[1], "/dev/a") -- Mount the first hard drive to /dev/a/
-- Assuming there is a file at '/dev/a/libs/graphics.lua'
require("/dev/a/libs/graphics.lua")
```
# Injected Global Variables
After using `require('somelib.lua')` inside our **source-script** `somelib.lua` will have the following global functions and variables injected into it's environment, congratulations!


> **require(string[, bool])** | Require files from the virtual hard drives with **Injected Global Variables**.  
> [string] Path to the file you want to require. Absolute or Relative to current file.  
> [bool] Should we catch any errors the file throws or let you catch it. Default: false  
> **Returns whatever file returns.**

> **include(string[, bool])** | Include strings containing a lua script with **Injected Global Variables**.  
> [string] A script contained within a string, f.e. a console entry.  
> [bool] Should we catch any errors the file throws or let you catch it. Default: false  
> **Returns whatever script returns.**

> **[string] FILE**  
>  A Global variable containing the path to the current file.

> **[string] DIR**  
> A Global variable containing the working directory. This is usually the directory containing **FILE** but when using **include** it points to the calling files directory.