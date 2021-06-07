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

John; Let me know if you need more help on Forth. When I implemented Firth I was still pretty much a beginner in the language. 

I'm currently working on an updated and I think better version of Forth to run on the Z80. The goal with a little help on the hardware side from Craig Jones is a practical Forth development system.
Wed 8:12 AM
You sent June 2 at 8:12 AM
Mon 12:04 PM
You sent Yesterday at 12:04 PM
i looked at ur zeforth, compiles to 4.5k, wow almost fits.
Mon 1:05 PM

John sent Yesterday at 1:14 PM
it's coming along. I'm not sure what the size is, I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. this will be a more complete Forth than Firth although I may mix more of the code between the two projects to get the right mix.
John sent Yesterday at 1:14 PM
you should be able to read the zeforth more easily, this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor
John sent Yesterday at 1:14 PM
it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free forth documents and charging money for them 😡)
John sent Yesterday at 1:14 PM
I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. I have a few ideas, not as small as STABLE or SIMPL but more capable.
John sent Yesterday at 1:14 PM
my plan is for a series of posts on how zeforth works in the tec-1 group because there's not enough Forth talk in that group! 😁 but not until I've got it running on real hardware. Nothing abstract or simulated.
You sent Yesterday at 1:23 PM
u are such an awesome man!! yes forth chat is needed in out group. when combined with a little hardware were off.  if we had a four command forth. ie read write run asm that concats between : ; i can throw projects into the group.
You sent Yesterday at 1:23 PM
out our

John sent Yesterday at 1:25 PM
yeah a Forth style assembler is really needed. they exist, normal assembler is so under powered when compared with Forth but forth is really just a fancy macro system really. I need to think about that a bit more.
You sent Yesterday at 1:40 PM
awsome. im all for this creative retro. analysis, splitting the z80 atom. all the best things were invented 50+ years ago, including us. ohhh macros. just got a shiver lol. but ur right. it amazing how fancy the assembler syntax gets and its parallel forth universe buddy.
You sent Yesterday at 1:41 PM
the 3 dimensional asm universe plus the firth macro dimention and worm hole concatenation.
You sent Yesterday at 1:43 PM
the four command forth would be stripped firth and add asm inline? its like subtractive programmy?
You sent Yesterday at 1:44 PM
i found out the other day the out() can out put three bytes simultaneously on data and addresses lines
Mon 2:57 PM

John sent Yesterday at 2:57 PM
yes that's one of those z80 instructions. we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). there are a lot of things like that. 

One of the tedious things about assembly for the z80 is that it has over 700 instruction really do all that much. you could imagine a series of Forth compile time words that worked more like this

( add two numbers n n -- n )
: + C! add ;

or something. I need to think about this a bit more.
Mon 3:31 PM
You sent Yesterday at 3:31 PM



