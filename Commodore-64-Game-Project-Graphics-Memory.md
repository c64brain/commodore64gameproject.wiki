********************************************************************************
New page: "Assembly Project 2020 Graphics Memory"
********************************************************************************
https://www.c64brain.com/uncategorized/c64-assembly-project-2020-graphics-memory/


Introduction - Main.asm
 - intialize constants and variables


(Setup Graphics Memory)
 - setup VIC bank
 - define character set and screen memory (VIC_MEMORY_CONTROL)
 - Load the Processor Port ($0001) and turn off LRAM (Basic), HIRAM (Kernal), and CHAREN (Character ROM).

(Copy Sprite data from ROM to RAM memory)
- Move 2048 bytes of character data to a free area of RAM memory.

jsr CopyChars
--------------------------------------------------
(Screen Setup)

This area is used to setup our screen colors, copy screens to a pointer, clear screens, and intialize our scroll constants.


Variable(s):
- Set background color
- Set character set multicolors
- Load our screens copied earlier to a pointer
 (LoadPointer)

(Clear Screens)
-SCREEN1_MEM: Clear first screen  
-SCREEN2_MEM: Clear second screen  
-SCORE_SCREEN: Clear Score Screen  

----------------------------------------------------------
(Scroll Counters)

Here we setup scroll counters for pixels scrolls and several other constants

Variable(s):
-SCROLL_COUNT_Y: Vertical scroll
-SCROLL_COUNT_X: Horizontal scroll
-SCROLL_STOP: Stop scrolling the screen 
-SCROLL_DIRECTION: Which way is the sprite moving in?
-SCROLL_SPEED: How fast is the screen moving?
