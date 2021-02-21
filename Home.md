 ## Abstract
Forth, TEC-1, Z80, 

## Literature Review
https://dev.to/jhlagado/structured-programming-in-z80-assembly-554d

https://github.com/jhlagado/struct-z80

## Theory - testable
"Forth is a simple, yet extensible language; its modularity and extensibility permit writing significant programs. A Forth environment combines the compiler with an interactive shell, where the user defines and runs subroutines called words. Words can be tested, redefined, and debugged as the source is entered without recompiling or restarting the whole program. All syntactic elements, including variables and basic operators, are defined as words. Forth environments vary in how the resulting program is stored, but ideally running the program has the same effect as manually re-entering the source." (wiki)

Historically Forth has proven itself in machine control over 50 years. Firth of Forth can also.
* To prove its a viable and robust system
* Review and expand it technically until comprehensively complete.


## Prediction
"This is where the project gets interesting but nothing is ever smooth sailing, it's always hard" (John Hardy 2020)

Forth will make the tec-1 easier to use, faster and more powerful.

## Method 

1. Install working serial port addon to TEC-1.
* "Firth is designed to run using a Motorola 6850 ACIA serial chip mapped to ports $80 and $81 (or 0x80 and 0x81) as per the hardware arrangement designed by Grant Searle." (Hardy 2020). 
* Serial HW
  * https://github.com/SteveJustin1963/tec-BANG
  * https://github.com/SteveJustin1963/tec-SERIAL-BG
  * https://github.com/SteveJustin1963/tec-VIDEO-BG
  * https://github.com/SteveJustin1963/tec-APUS
  
2. Transfer Forth .bin to TEC-1 and run
* Code setup
  * Source https://github.com/jhlagado/firth 
  * Configure RAM ROM settings in main.Z80
  * Compile and extract .bin
* Transfer
  * burn a EPROM
  * load a NVRAM in place of ROM
  * https://github.com/SteveJustin1963/tec-BOOT 
  * https://github.com/SteveJustin1963/tec-ROM-EM-BG 
  * Binary upload like RS2014

3. Testing
* Confirm in asm80.com
  * https://github.com/jhlagado/firth#Listing-words
* Terminal tests
* Science test https://github.com/SteveJustin1963/tec-FORTH-SCIENTIFIC
* AM9511 test 
* Test code from different sites
 * https://jupiter-ace.co.uk/index.html
 * https://sites.google.com/site/libby8dev/fignition


## Report, figures, tables

## Results

## Discuss objectively, scientific significance 

## Conclusion 

## Acknowledgements

https://www.facebook.com/jhlagado

https://www.facebook.com/otherunicorn

https://en.wikipedia.org/wiki/Charles_H._Moore

## References
https://en.wikipedia.org/wiki/Forth_(programming_language)

https://en.wikipedia.org/wiki/Firth

http://pygmy.utoh.org/3ins4th.html

https://github.com/rachel8973/RC2014-FORTH

## Iterate, new hypotheses or predictions
* flowchart Johns code
* Squeeze code down to 4k, 2k, 1k 
* https://github.com/jhlagado/SerMon
* ideas from http://www.w3group.de/stable_glossar.html 

Many new Forth projects can be explored more easily such as;
* controlling a telescope and connecting to star maps
* play with AI and resonating circuits and expand into robotics 


##  Journal
7 feb 2021

Hi i want to run your forth only in ram from 800-3000, 6 stacked 2k ram chips. what is the correct config for constants.z80 file ? so it all fits in there? thanks. i have tried but usucessful. 

John; sent February 7 at 1:42 AM
Hi Stephen I have a series of constants declared in a file. I guess it could be moved up into ram but there's still the serial communicated. Right now that's expecting a routine at 38h because of interrupt mode 1. Forth is written to start at 0 because that's where reset puts the PC but if you can jump to 800 then the code could be moved there. I can test all this but what about the interrupt vector problem? There are ways around then but interrupt mode 2 is fairly complicated

You sent February 7 at 9:40 PM
thanks John, Ill have to study on int modes. btw whats the way to find each code block for each forth word? was hoping to use them as subs in asm code am writing.

John sent February 7 at 9:53 PM
Each forth word has a label with its name on it. So the name usually follows the ascii chars in the word. Fur example add word is called PLUS the multiply is STAR etc 

it's easier to call machine code from Forth than the other way round. I can explain the way the forth engine works but that would probably be easier over a Zoom chat sometime. Basically you have two pointers HL and DE which point at the current and next instruction. You need to set it up right before you call a Forth word and getting back again. 

Also Forth has special uses for the BC and the IX registers. So my advice is for you to write your to level routines in Forth and only call into machine code routines when needed to speed them up.

21 feb 2021
mod ram stack and rom

https://github.com/SteveJustin1963/tec-RAM-STACK-4k



