# tec-FORTH

![](https://github.com/SteveJustin1963/tec-FORTH/blob/master/forth3d-1.png)

## Abstract
Forth, TEC-1, Z80, 

## Literature Review
https://dev.to/jhlagado/structured-programming-in-z80-assembly-554d
https://github.com/jhlagado/struct-z80

## Introduction 

Our honorary genius, John Hardy has developed "Firth of Forth" (2019) for the TEC-1. "I think people need to write more assembly language to appreciate the power of Forth. It's actually the solution to many problems but it requires exposure to those problem to understand them. Forth is the highest level solution for 8 bit. C language requires 16 bit architectures at a minimum." (John Hardy 2020). This project is to test and confirm this powerful system. Trust me it's not easy.

## Observe and Question 
We don't care if ye-olde circa 1983 TEC-1 with a Z80 engine only has 2k ROM + upto 14k RAM, never seen a UART, 9511, CTC, SIO, DMA, PIO and DART, GPIO and blah-blah, hey “there's still a lot more that could and will be done with this design without deviating too much from the spirit of the original TEC-1” (John Hardy & Ken Stone). Now we have the TEC1-D. “We only need to design a small amount of interfacing circuitry and the balance achieved with a program… to promote machine code programming and learn the operation of control circuits. It's a continuing fully-fledged applications machine, with a micro operating system developed as a basic unit adapted to suit a wide range of specific situations...by installing some other language, we can give the TEC1, a native "language" for assembly code, to make programming easier [thats] all contained within the unit, at the cost of some RAM” [Ken Stone]. 

We want Forth to be that language and John Hardy has engineered a “Firth of Forth” targeting the TEC1! A good move because Forth has “an easy syntax, is extensible, modular and permits significant programming, in an environment that combines a concatenative compiler with an interactive shell…its a threaded interpretive language for machine coding… and without recompiling… it can run in 4k of RAM… it’s used in science, physics, astronomy, even NASA. It just needs a serial port and about 4k of RAM”. An addon that has maths and serial IO such as AM9511 and the 6850 UART will help. 

I am dreaming of hundreds of Forth projects such as;
* integrate Stellarium, AM9511 and 6850, read rotary encoders, drive stepper motors to control a reflector telescope. 
* make a silicon brain covered with piezo transducers linked to reservoir-computing circuits, add sensors and expressions coding Forth to use IO, sound, speech, math, vision and a electroencephalography. Expand this into a robot. 

Historically Forth has proven itself in machine control over 50 years. Firth of Forth can also !
* To prove its a viable and robust system
* Review and expand it technically until comprehensively complete.

 
## Theory - testable
"Forth is a simple, yet extensible language; its modularity and extensibility permit writing significant programs. A Forth environment combines the compiler with an interactive shell, where the user defines and runs subroutines called words. Words can be tested, redefined, and debugged as the source is entered without recompiling or restarting the whole program. All syntactic elements, including variables and basic operators, are defined as words. Forth environments vary in how the resulting program is stored, but ideally running the program has the same effect as manually re-entering the source." (wiki)


## Prediction
"This is where the project gets interesting but nothing is ever smooth sailing, it's always hard" (John Hardy 2020)

## Method 

1. Install working serial port addon to TEC-1.
* "Firth is designed to run using a Motorola 6850 ACIA serial chip mapped to ports $80 and $81 (or 0x80 and 0x81) as per the hardware arrangement designed by Grant Searle." (Hardy 2020). 
* Serial HW
  * Consider https://github.com/SteveJustin1963/tec-BANG ...NA
  * Consider https://github.com/SteveJustin1963/tec-SERIAL-BG ...Yes March 2020
  * Consider https://github.com/SteveJustin1963/tec-VIDEO-BG with serial ...NA
  * Consider https://github.com/SteveJustin1963/tec-APUS ...under construction

1. Transfer Forth .bin to TEC-1 and run
* Code setup
  * Source https://github.com/jhlagado/firth 
  * Configure RAM ROM settings in main.Z80
  * Compile and extract .bin
* Transfer
  * Consider https://github.com/SteveJustin1963/tec-BOOT ...NA
  * Consider https://github.com/SteveJustin1963/tec-ROM-EM-BG ...yes...try

2. Testing
* Confirm in asm80.com
  * https://github.com/jhlagado/firth#Listing-words
* Terminal tests
  * Benchmark 
  * Figforth http://forth.org/OffeteStore/1010_SystemsGuideToFigForth.pdf
  * gforth 
  * Peter Forth
  * ANS
  * Science 
    * AM9511 
    * https://github.com/SteveJustin1963/tec-FORTH-SCIENTIFIC
  * Test code from https://jupiter-ace.co.uk/index.html
  * Test code form https://sites.google.com/site/libby8dev/fignition

## Test Journal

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


## Iterate, new hypotheses or predictions
* Make a n00b flowchart of Johns work
* New Forth-Monitor; Squeeze Forth + Monitor into 4k ROM, active additional address line. (Hardy 2020)
* https://github.com/jhlagado/SerMon
* look at http://www.w3group.de/stable_glossar.html and make a TEC-1 version


