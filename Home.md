# tec-FORTH

![](https://github.com/SteveJustin1963/tec-FORTH/blob/master/forth3d-1.png)

## Abstract
Forth, TEC-1, Z80, 

## Literature Review
https://dev.to/jhlagado/structured-programming-in-z80-assembly-554d
https://github.com/jhlagado/struct-z80

## Introduction 

Our honorary genius, John Hardy has developed "Firth of Forth" (2019) for the TEC-1. This project is to test and confirm this powerful system. Trust me!

## Observe and Question 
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
* Reflect findings into Firth docs
* Flow chart explanation; https://code2flow.com/ 
* New Forth-Monitor; Squeeze Forth + Monitor into 4k ROM, active additional address line. (Hardy 2020)





