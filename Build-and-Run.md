# Build And Run 

This little framework uses [SFML](https://www.sfml-dev.org/) as its foundation and it currently supports windows and macOS. 

There are multiple projects, each one inside each folder:
- [Blank Project](https://github.com/UbiTO-Campus/HackersNest/tree/main/UbiGame_Blank): The most basic empty project 
- [FlappBird Project](https://github.com/UbiTO-Campus/HackersNest/tree/main/UbiGame_FlappBird): Flappy Bird lookalike example

## Windows

Each project folder will contain a **UbiGame.sln** file that can be opened with [Visual Studio](https://visualstudio.microsoft.com/downloads/) (Community version is free). 

> :warning: VS2019 Community or later is needed to run the API straight from the repo, for older versions of Visual Studio, the UbiGame project configuration must be changed. UbiGame->Properties->Configuration Properties->General->Platform Toolset change this value to the VS version that you are working with.

## MacOS

The MacOS version is based on a Makefile. 

The process is the following: 

- Open a console at the project folder.
- run ```make``` to build
- run ```./output``` to run the game


> :warning: The first time the game attempts to run several permission popups might show up. Just give permission to the SMFL libraries to be executed. 

> :warning: If you are running from Terminal, permission must be granted to Terminal to consume keyboard input when not in focus.

### MacOS Catalina and newer
Keyboard input won't work without first granting input monitoring permissions to the app.  
Perform the following steps to fix it:
- Open ***Settings***
- Go to ***Security & Privacy***
- Select ***Input and Monitoring*** on the left scrolling pane
- On the list of apps on the right, make sure ***Terminal*** is checked
- Restart the ***Terminal*** app if it was already running
- Keyboard input should now be functional 

### Apple Silicon Macs
The included SFML library does not support ARM build targets. The solution is to build for x86 instead.  
To force a build for x86, run ```make``` like this:

```arch -x86_64 make```

You can then run the build as any other regular executable.  
The game will be automatically run using Rosetta 2 emulation.