# tec-FORTH

![](https://github.com/SteveJustin1963/tec-FORTH/blob/master/forth3d-1.png)

## Abstract
Forth, TEC-1, Z80, 

## Literature Review
https://dev.to/jhlagado/structured-programming-in-z80-assembly-554d
https://github.com/jhlagado/struct-z80

## Introduction 

Our honorary genius, John Hardy has developed "Firth of Forth" (2019) for the TEC-1. This project is to test and confirm this powerful system. Trust me its not easy.

## Observe and Question 
We don't care if ye-olde circa 1983 TEC-1 with a Z80 engine only has 2k ROM + upto 14k RAM, never seen a UART, 9511, CTC, SIO, DMA, PIO and DART, GPIO and blah-blah, hey “there's still a lot more that could [has been] done with this design without deviating too much from the spirit of the original TEC-1” (John Hardy & Ken Stone). Now we have the TEC1-D. “We only need to design a small amount of interfacing circuitry and the balance achieved with a program… to promote machine code programming and learn the operation of control circuits. It's a continuing fully-fledged applications machine, with a micro operating system developed as a basic unit adapted to suit a wide range of specific situations...by installing some other language, we can give the TEC1, a native "language" for assembly code, to make programming easier [thats] all contained within the unit, at the cost of some RAM” [Ken Stone]. We want Forth to be that language and John Hardy has engineered a “Firth of Forth” targeting the TEC1! A good move because Forth has “an easy syntax, is extensible, modular and permits significant programing, in an environment that combines a concatenative compiler with an interactive shell…its a threaded interpretive language for machine coding… and without recompiling… it can run in 4k of RAM… it’s used in science, physics, astronomy, even NASA. It just needs a serial port and about 4k of RAM”. An addon thats has maths and serial IO such as AM9511 and the 6850 UART will help. 

Possible apps; integrate Stellarium star map, via serial IO to tecMath (9511 position and serial 6850) using tec-Forth and read rotary encoders and drive stepper motors to control a circa 1977 reflector telescopes. We call this tec-SCOPE. 
  Next we make a tec-BRAIN using flexible red silicon brain and piezo transducers covered under by a glass jar, linked to reservoir-computing circuits. We add senses and expressions using IO, sound, speech, math, vision and a electroencephalography. The the tecBOT is alive! He’s called ROBOX, the SETI alien face cross Awesom-O. 



* Forth has proven i
* Is "Firth of Forth" a viable and robust Forth?
* Review the technical manual and expand until comprehensively complete.

 
## Theory - testable
* Test and report any bugs back through git. 


## Prediction
"This is where the project gets interesting but nothing is ever smooth sailing, it's always hard" (Hardy 2020)

## Method 

1. Install working serial port addon to TEC-1.
* "Firth is designed to run using a Motorola 6850 ACIA serial chip mapped to ports $80 and $81 (or 0x80 and 0x81) as per the hardware arrangement designed by Grant Searle." (Hardy 2020). 
* Serial HW
  * Consider https://github.com/SteveJustin1963/tec-BANG ...NA
  * Consider https://github.com/SteveJustin1963/tec-SERIAL-BG ...NA
  * Consider https://github.com/SteveJustin1963/tec-VIDEO-BG with serial ...NA
  * Consider https://github.com/SteveJustin1963/tec-APUS ...try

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
* Make a n00b flowchart
* New Forth-Monitor; Squeeze Forth + Monitor into 4k ROM, active additional address line. (Hardy 2020)
  * https://github.com/jhlagado/SerMon




