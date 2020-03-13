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

1. Load Forth into TEC-1
* enough ram/rom?
* BitBang and hex file transfer in Zip archive, n.a. (Robertson 2019).
* https://github.com/SteveJustin1963/tec-BANG, n.a. (Justin 2020).
* https://github.com/SteveJustin1963/tec-SERIAL-BG, development rebooted March 2020, na for test (Gremmett 2019).
* https://github.com/SteveJustin1963/tec-VIDEO-BG with serial n.a. (Gremmett 2019).
* https://github.com/SteveJustin1963/tec-BOOT n.a. (Justin 2020).
* https://github.com/SteveJustin1963/tec-ROM-EM-BG, ROM Emulator ready!
* Transfer https://github.com/jhlagado/firth to TEC-1. "Firth is designed to run using a Motorola 6850 ACIA serial chip mapped to ports $80 and $81 (or 0x80 and 0x81) as per the hardware arrangement designed by Grant Searle." (Hardy 2020). 
* https://github.com/SteveJustin1963/tec-APUS, AM9511 + 6850, dev

2. Install serial port
* https://github.com/SteveJustin1963/tec-SERIAL-BG na
* https://github.com/SteveJustin1963/tec-BANG na
* https://github.com/SteveJustin1963/tec-APUS, proto ready
3. JH internal tests
4. word testa listed in https://github.com/jhlagado/firth#Listing-words
5. Word tests 
* Standard benchmark tests  
* Figforth tests
* gforth tests
* http://forth.org/OffeteStore/1010_SystemsGuideToFigForth.pdf
* Peter Forth tests
* ANS test
* extended word tests
* https://github.com/SteveJustin1963/tec-FORTH-SCIENTIFIC

9. AM9511 test 
* alpha code

## Test Journal
1. test code on asm80.com
* simple maths, + - / * works
* Q; when writing say ; test 4 4 + . ;

run test get 8, all good, but

 * how list new words?
 * how to show the contents of test?

## Report, figures, tables

## Results

## Discuss objectively, scientific significance 

## Conclusion 

## Acknowledgements

https://www.facebook.com/jhlagado

https://www.facebook.com/otherunicorn

https://en.wikipedia.org/wiki/Charles_H._Moore

## References

Hardy, John 2020, https://docs.google.com/spreadsheets/d/196W4LSZB3WT3BBj0CI_23vvdlKwxeybq7q1GpcKLlhA/edit#gid=0&range=A21

Robertson, Jim (2019) https://docs.google.com/spreadsheets/d/196W4LSZB3WT3BBj0CI_23vvdlKwxeybq7q1GpcKLlhA/edit#gid=756830046&range=A2 

Justin, Steve "tec-BANG", https://github.com/SteveJustin1963/tec-BANG

Gremmett, Benn 2019, https://docs.google.com/spreadsheets/d/196W4LSZB3WT3BBj0CI_23vvdlKwxeybq7q1GpcKLlhA/edit#gid=1031750592&range=A4

https://en.wikipedia.org/wiki/Forth_(programming_language)

https://en.wikipedia.org/wiki/Firth

http://pygmy.utoh.org/3ins4th.html

## Iterate, new hypotheses or predictions
1. Reflect findings into Firth docs
2, Flow chart explanation; https://code2flow.com/ 
2. New Forth-Monitor; Squeeze Forth + Monitor into 4k ROM, active additional address line. (Hardy 2020)
3. Test with https://github.com/SteveJustin1963/TEC-1D-MJ 





