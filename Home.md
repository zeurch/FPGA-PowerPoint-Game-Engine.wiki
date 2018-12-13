# FPGA PowerPoint  Game Engine 
 By Alejandro Cabrerizo and William Zeurcher 

## **Low-level Description:**

Our goal was to create a game engine capable of creating a basic two-dimensional game in Verilog to be played on a field programmable board (FPGA). This game engine will include an easy way to draw squares, pictures and sprits onto a screen using  the VGA output.  The game will also include basic collisions with static object (boarders) and moving objects (other shapes and pictures). The game engine will support both mouse and keyboard-based movement. We plan on natively supporting the arrow keys and “wasd” movement with the option of expanding later.  

The game engine is written in two languages:  c-sharp, and Verilog. The c-sharp program is called “PowerPointVerilogEngineDesigner”. This program will convert a PowerPoint slide into Verilog code. Within PowerPoint the user will be able to give each shape/picture different properties. These properties include: how you will control the object movement (mouse, arrow keys, “wasd”), speed of any movement (based on frame rate), transparency, layers of objects, object boarders, and collisions/boundaries. 

The c-sharp program creates a file called “I8Verilog_main.v”. This file is updated every time you run the c-sharp program and reflects any changes you made to the PowerPoint. There also are other supporting files written in Verilog. These files take care of handling communication between the mouse, keyboard, Universal Asynchronous Receiver/Transmitter port (UART) (you can use this to communicate with a computer or an Arduino), and the computer screen.  A program called Quatrus will compile all the Verilog code and “program” it to the FPGA. 

## **Basics:** 
This game engine will give a developer an easy to use tool to make two-dimensional games on a Altera De2-115 boards, but could easy be made to run on other FPGAs . It also includes many libraries developers can use for other projects. We tried our best to make each library run independently of the others, so you can pick and choice the features you would like to use.  While using this program make sure never to write code in “I8Verilog_main.v”. This code will be overwritten if you rerun the “PowerPointToVerilog” compiler.  All pictures that are saved into ram will be using 5-bit per color and one bit saying if the pixel is transparent (16 total bits). The compiler will automatically compress from the standard eight-bit color to five-bit color. You can also make picture scale using the compiler. This is a very effective way of saving memory.   If you have any question, feel free to email Alejandro Cabrerizo (cabrera@miamioh.edu) or William Zeurcher(zeurchww@miamioh.edu).

## **Our Game:**
We used this compiler to write our own version of “Flappy Bird”. Our version of Flappy Bird is a two-player game. One player places the pipes, while the other player, the bird, tries to go in-between the pipes. The bird in our game is controlled using your hand and a height sensor. The player who places the pipes use a joystick connected to an Arduino and a button. The Arduino communicates using the UART protocol with the FPGA. The joy stick, height sensor, and the button are contained in a 3’d printed box (see attached photo). The box also contains a fan, speaker, and a light ring to show your score. The fans are used when the bird experiences wind in the game.  To win the game, the bird tries to get a score of 36.  The bird can collect lives by running into clouds.  The player placing the pipes can only win by having the bird collide with pipes and louse all  the birds lives. The game starts off very easy; however, as the score increases the speed of the pipes also increase. 


![](https://i.imgur.com/ncW8t0o.jpg)


## **Problems and solutions:**
When we were in lab, we noticed how hard it was to make any small change to what is being displayed on the screen. This led us to the idea of using a program that would be capable of making these changes for us. We also wish to have a visual way of designing what the screen would look like. This led us to using PowerPoint to design our screen layout.  

The next problem we had was loading pictures from the PowerPoint into ram instead of using registers (a very costly way of storing pictures). We first tried to load the pictures using Universal Asynchronous Receiver/Transmitter port (UART). We ran into some major problems with timing due to the protocol being asynchronous (no shared clock). We kept having corrupted data packets that would appear as random colored pixels.  We solved this problem by preloading all the ram using our c-sharp program.  However, this has led itself to another problem. We only have 2MB of SDRam (our ram of choice due to it speed), so we had to come up with a program to compress the pictures so more then just one or two could fit.  Besides just supporting pictures this program lets you make sprits using a horizontal line of pictures. This means you can now make it appear that the pictures have movement. 

Another problem we ran into was screen tearing. This happened when an object is moving while it is still being drawn. A VGA monitor writes pixels one line at a time on the horizontal axis. This means if you are moving faster then it can write the object, edges will not look straight. To fix this problem we made a special clock for the animations to run on. Now, the animations only move while the screen is in it sync state (h-sync).  This fixed all the tearing problems.  
## **Background:**

We were able to find a library in c-sharp that reads PowerPoints and gives the properties of each shape and pictures. This was the starting point of our project. We now could write a program that would copy a side from PowerPoint into Verilog. However, this program can only support up to 5 PowerPoint slides or it will not run.

## **Useful Tags for PowerPoint:**
Supported Tags  	Operation of tag

[NAME=______];   	Gives the object a name. This is need on all objects and pictures

[MOVEABLE];	        Tells the compiler to make this object movable. If you use this tag and don’t give it a desired 
                        way of movement. Then it will add the nameX and nameY to the header of the file 
 
[BORDER];	        Lets the compiler know to bounce it off the giver border or the edges of the screen

[TRANSPARENT];	        Let the compiler know to use the object or pictures set transparency

[BOUNCING];	        This tells the compiler to make the object bounce around the screen

[AnimationSpeed=___];   The speed the object will travel per frame refresh (60 screen refreshes per second)(speed in in 
                        pixels)

[MEMORY];	        Tell the compiler to store the picture into ram

[COMPRESIONLEVEL=___];	How much you would like to compress the image. Default is one

[CURSOR];	        Tells the compiler to make this object controlled by the mouse. 

[COLORBITS=____];	How many bits you wish to use for each color (RGB). Only use this if the image is not being stored 
                        in memory

[WASDMovement];         This object will move with the “wasd” keys. Must also have the tag [MOVEABLE];

[ARROWMovement];	This object will move with the  arrow keys. Must also have the tag [MOVEABLE];

[SKIPX]; or [SKIPY];	Tell the compiler you wish to skip part of the picture.

[VISIBLE];	        Tell the compiler you wish to control when this picture is visible.

## **Protocol in this project:**
PS2-port (Created implication to use a ps2 keyboard and mouse)

PNG files  (Loading PNG file; size reduction, color bit compression, ram storage format)  

UART (Created implication to communicate to an Arduino)

PowerPoint (Loading PowerPoint slides)

VGA  (Created a protocol to communicate to the onboard chip)

PWM controllers (Created PWM to control buzzers and mounters)


## **Citations:**
Timings from VGA screen: https://timetoexplore.net/blog/video-timings-vga-720p-1080p

PS2 controller:  http://www.eecg.toronto.edu/~jayar/ece241_08F/AudioVideoCores/ps2/ps2.htm  
 
Flapping bird: http://pixeljoint.com/files/icons/full/__1055___1086___1083___1077___1090_100_100.gif
## **Videos and Pictures:**
