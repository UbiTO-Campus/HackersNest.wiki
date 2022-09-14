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
- Open _Settings_
- Go to _Security & Privacy_
- Select _Input and Monitoring_ on the left scrolling pane
- On the list of apps on the right, make sure _Terminal_ is checked
- Restart the _Terminal_ app if it was already running
- Keyboard input should now be functional 

### Apple Silicon Macs
The included SFML library does not support ARM build targets. The solution is to build for x86 instead.  
To force a build for x86, run ```make``` like this:

```arch -x86_64 make```

You can then run the build as any other regular executable.  
The game will automatically be run using Rosetta 2 emulation.

**Bypassing Codesign**  

Apple Silicon Macs requires signed code for running executables. This also includes any dynamic link libraries the application may need to load.  

To bypass this requirement, follow these steps:  
 
- Open _Terminal_ and run this command to enable developer-mode terminal:  
 `spctl developer-mode enable-terminal`
- Go to System Preferences > Security & Privacy > Privacy and find _Developer Tools_ on the left scrolling pane
- Tick the checkbox next to _Terminal_

More detailed instructions can be found in this link:  https://wiki.lazarus.freepascal.org/Code_Signing_for_macOS 