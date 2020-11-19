## Intro

This walkthrough will cover taking a watertight .obj file and generating collision boxes for it, with 2 different goals and two different export methods. The 2 goals are:

1. Optimize for speed
2. Optimize for accuracy

The two export methods are:

1. To autobox's .box file
2. With a special use .lua program for single node objects

Okay, with that out of the way, let's get crackin.

## Walkthrough

### Part I Download source code and set up lua

I'm doing my walkthroughs on windows, as these users tend to be the non-programmer types, so I will be setting up according to the [Windows Setup Guide](/ExeVirus/boxgen/wiki/Windows-Setup-Guide). 

Here is a screenshot of my ready-to-go setup:

<p align="center"><img alt="windows setup screenshot" src="https://github.com/ExeVirus/boxgen/wiki/assets/windows_setup_screenshot.jpg" width="300"></p>

---

### PART II Download .obj file to be used

I'm going to cheat here with some .obj files I know are watertight, because I made them :wink:. Specifically the one I will be using is called *spike.obj* from my [rocks](https://github.com/ExeVirus/rocks) mod. It was coincindentally this mod that led me to create this program. 

Anyways, here's a screenshot of that .obj:

<p align="center"><img alt="windows setup screenshot" src="https://github.com/ExeVirus/boxgen/wiki/assets/spike.jpg" width="300"></p>

Note that this object is mostly centered on 0,0,0 but it extends partially below -1.5 and so can/should be represented by 2 nodes. I did not have this program however, so I just did one node and left the bottom part of the object with a slgihtly improper collision box. These are decisions I leave to you, as the mod maker. 

This time, however, we are going to do both methods so you can see how boxgen works. I reccomend grabing the same .obj yourself: [download spike.obj](https://raw.githubusercontent.com/ExeVirus/rocks/master/models/spike.obj)-- save the file manually as "spike.obj". 

Place spike.obj into your boxgen/models folder for use on the next step. 

---

### PART III Let's try to generate some boxes!

##### Via command prompt
This is the hardish, but useful later way:

1. Open cmd.exe (command prompt)
2. Then type:
```
cd 
```
with a space after.
3. Open file explorer and find the boxgen folder. Copy the address in the top of explorer once you get there.
4. Go back to your waiting command prompt and [right click] to paste the address. Hit [enter].
5. You are now in the right folder in command prompt, congradulations! 
6. type this command:
```
run.bat run.lua -c models/spike.obj
```
or for linux:
```
luajit run.lua -c models/spike.obj
```

Congrats, you just generated your first boxes for spike.obj! 
You can view them by opening the boxes.html file that was generated in the boxgen folder:

<p align="center"><img alt="boxgen folder with boxes.html" src="https://github.com/ExeVirus/boxgen/wiki/assets/folder_boxes.jpg" width="250"></p>

Mine looks like this:

<p align="center"><img alt="spike.obj in boxes.html" src="https://github.com/ExeVirus/boxgen/wiki/assets/spike1.jpg" width="250"></p>

To see the rest of the options available, in command prompt type:
```
run.bat run.lua -h
```
output:
```





```

Notice that the help.lua says there are other ways to specify how to run the program besides run.lua. I'm going to show you the setting file method, by overrideing settings.lua but keep in mind you can copy that file and specify any valid settings.lua file you want, just as the help says. 

##### via settings.lua

This is really simple to explain, just open the settings.lua file with a text editor (like notepad) and read it. It will explain all the values decently well. 

For those who really wnat to be told, just change the 7th line to:

```lua
settings.filename = "models/spike.obj"
```

To run the lua program, just double click the "run.bat" file. (on linux, you have to still use the terminal, unless you write a bash script).

Okay with that out of the way, let's move onto trying to get a more optimized result from boxifying

---

### Part IV Optimize for accuracy




