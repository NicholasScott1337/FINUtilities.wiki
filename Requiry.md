# Getting Started
Requiry is a simple solution to using `require` in FicsIt-Networks that propagates itself down the chain of files to provide absolute or relative `require` functionality as expected. It originally started as a part of a larger BOOT system but I figured it was handy enough to drop into any starter script. 

## Init Filesystem
First we should initialize our filesystem in our eeprom so we can do hard drive stuff.
```lua
filesystem.initFileSystem("/dev") -- Init as /dev/
filesystem.mount("/dev/"..filesystem.childs("/dev")[1], "/dev/a") -- Mount the first hard drive to /dev/a/
```

## Import
This will pull the script from the raw link [/main/requiry.lua](https://raw.githubusercontent.com/NicholasScott1337/FINUtilities/main/requiry.lua) if it doesn't exist on the hard drive and then execute it:
```lua
if (not filesystem.isFile("/dev/a/require.lua")) then
  local request = computer.getPCIDevices(findClass("FINInternetCard"))[1]:request("https://raw.githubusercontent.com/NicholasScott1337/FINUtilities/main/requiry.lua", "GET", "")
  local f = filesystem.open("/dev/a/require.lua", "w")
  f:write(table.pack(request:await())[2]) f:close()
end

filesystem.doFile("/dev/a/require.lua")
```
Alternatively you can just copy the 2 functions from the raw link above and paste them at the top of your script.

⚠️*Within* the **source script** you only have access to `require(string[, bool])` and `import(string, string[, bool, bool])`⚠️

# Injected Global Variables
After using `require('/dev/a/somelib.lua')` `/dev/a/somelib.lua` will have the following global functions and variables injected into it's environment, congratulations!

### require(string[, bool])
> Require files from the virtual hard drives with **Injected Global Variables**.  
> [string] Path | Path to the file you want to require. Absolute in source script, absolute or relative elsewhere.  
> [bool:false] PCall | Should we catch any errors the file throws or let you catch it. Default: false  
> **Returns whatever file returns.**   

### import(string, string[, bool, bool])
> Requires file from the virtual hard drive OR downloads and saves it if it doesn't exist.
> [string] Path | Path to the file you want to require. Absolute in source script, absolute or relative elsewhere.  
> [string] URL | URL of where the file is stored and can be retrieved with a "GET" request.  
> [bool:false] FORCE | Force redownload of script from URL instead of checking hard drive. Default false  
> [bool:false] PCall | Should we catch any errors the file throws or let you catch it. Default false  

### include(string[, bool])
> Include strings containing a lua script with **Injected Global Variables**.  
> [string]     Script | A script contained within a string, f.e. a console entry.  
> [bool:false] PCall  | Should we catch any errors the file throws or let you catch it. Default: false  
> **Returns whatever script returns.**

### string FILE 
>  A Global variable containing the path to the current file.

### string DIR
> A Global variable containing the working directory. This is usually the directory containing **FILE** but when using **include** it points to the calling files directory.  


# How It Works
A brief overview of how it works behind the scenes.  

When a file is required from the **Source Script** `require("/dev/a/somelib.lua")` it will **almost** always be an absolute path as the script won't have any context as to where the **Source Script** is in the filesystem but any file ran w/ `require` can use relative paths. The file contents will be read by using seek to determine the size.
```lua
local file = filesystem.open(fileName, "r")
local size = file:seek("end") file:seek("set")
local contents = file:read(size) file:close()
```
The contents are then "compiled" with `load(string, NameInErrorInsteadOfString, nil, Custom_ENV)` and a custom _ENV is given to the load that has a metatable = `{__index = _G}` so it will prioritize the functions in custom _ENV before checking the real global table. This custom global table is created for every file and contains a custom `require()` and `include()` that contains the filename. 
```lua
local GlobalPassthrough = {require = function() .. end, include = function() .. end, FILE = ..,  DIR = ..}
setmetatable(GlobalPassthrough, {__index = _G})
local func = load(contents, fileName, nil, GlobalPassthrough)
```
If it is flagged as PCall then we will use `pcall` otherwise we just run it.
```lua
if (PCall) then
  return pcall(func)
else
  return func()
end
```  