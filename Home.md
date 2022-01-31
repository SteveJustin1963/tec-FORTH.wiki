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


000000000000000000000000000

Help Desk (FORTH, Inc.) <support@forth.com>
Sat, Jan 26, 2019, 2:47 AM
to me

Sorry, we do not support anything that old (other than the 8051, which seemingly will live forever).

If you want to learn SwiftX on a modern processor (32-bit ARM Cortex-M4), check out the NXP FRDM-K64F eval board. It’s cheap and has lots of stuff to play with. It runs SwiftX off the shelf.

https://www.nxp.com/support/developer-resources/evaluation-and-development-boards/freedom-development-boards/mcu-boards/freedom-development-platform-for-kinetis-k64-k63-and-k24-mcus:FRDM-K64F


—Leon


On Jan 24, 2019, at 20:39, Steve Justin <support@forth.com> wrote:

Name
Steve Justin
Company (optional)
hobby
E-mail
stevejustin1963@gmail.com
Subject
swiftx z80
Check any that apply
Embedded systems
Message
do you have an evail or cost for embedded swiftx-z80 ?
i want to run it on Tec-1, a very small hobby z80 trainer
http://www.talkingelectronics.com/TE-1-15_pdfs/TE-Issue10.pdf
please advise

00000000000000000000000000000000000000


Charles Moore <charleshmoore@icloud.com>
Thu, May 23, 2019, 8:02 AM
to me

Sorry. Been there done that. I’ve put Forth on many platforms, though not the Z80.

I’m busy with a new version for the PC, based on colorForth. As usual, it’ll be very different from classic Forth.

Thanks for your interest.



Steve Justin <stevejustin1963@gmail.com>
Tue, May 21, 2019, 11:16 AM
to chuck



HI Chuck,

I am honored to be able to contact you. I am part of a group of old farts (I am 56) who love working with vintage computers and especially an Australian home grown Z80 computer called the TEC-1 designed in 1983.

I am a big fan of your forth, having only discovering it in 2018. I love sticking it to the big guy and opposing the establishment with the small TEC-1.

Perhaps you have had enough of coding, but could I commission you and pay you to write a forth for our beloved TEC-1 computer? It would be historic for us and a lasting legacy of your genius.

 

Love from down under

Yours,

Stephen Justin



00000000000000000000000000000000000000000000000


Re: [CamelForth] port forth to TEC-1 Z80
Personal

Brad Rodriguez <bj@camelforth.com>
Sun, Apr 7, 2019, 11:48 PM
to me

Hi Steve,

I hadn't previously heard of the TEC-1, but a glance at its Wikipedia
page reminds me of the 6502-based KIM-1.  You'll certainly need
additional I/O for the Forth terminal, and a serial port is probably
both the simplest and most versatile solution.

One concern is that, according to Wikipedia, the TEC-1 has only 4K of
ROM.  For CamelForth you will need 8K of ROM.  2K of RAM will be
sufficient for the Forth kernel, but won't leave a lot of room for
applications.

For comparison, a lot of work has been done with CamelForth on the
MSP430G2553, with 8K of kernel ROM, 8K of Flash ROM for applications,
and 512 bytes of RAM.  On the TEC-1 you'll probably want to put
applications in RAM.  (Perhaps battery-backed static RAM.)

I think that, once you've got the serial port working, you'll find that
Z80 CamelForth is easy to port.  You just need to write three serial I/O
routines (KEY, KEY?, and EMIT), and to adjust the memory map.  Feel free
to send questions from time to time.  But I'd prefer not to get into a
paid-support arrangement right now.

Regards,
Brad

On Fri, 5 Apr 2019 07:15:54 +0000
Steve Justin <stevejustin1963@gmail.com> wrote:

> hi. very interested to get forth running on an Australian z80 trainer
> called Tec-1. circa 1983. The designers have revived it 2018 and has a
> strong following supported by techs in fb australian vintage computer
> group. i am a hobby tech with a huge love for forth. i am willing to
> pay for help. as the tec1 lacks serial io. am currently building that
> in the hope to get forth season running. regs steve

oooooooooooooooooooooooooooooooooo

Stephen Pelc
 1 mutual friend
Managing Director at Microprocessor Engineering Ltd
University of Southampton
Stephen Justin
J6tun1fpe7 22o3g,cn t20iuie9g20  · 
On behalf of our group members, I would like to extend a warm welcome to Stephen Pelc into our group. He is the founder of MPE Forth and is a leader in Forth code and embedded development work. He has legacy Forth code that supports Z80 systems that is free under non-commercial use. Of interest is his system that can operate in tethered mode and would allow development of very compact small Forth code that can run on our TEC-1. Thank you Stephen. https://www.mpeforth.com/



Stephen Justin TEC-1 Z80
Personal

Steve Justin <stevejustin1963@gmail.com>
Attachments
Jun 17, 2020, 3:50 PM
to Stephen

RE Stephen Justin from Australia re TEC-1 Z80 needing training and tethered forth.

Dear Stephen,
was good to talk with you yesterday.

Info per needs attached

------



Dear Stephen,
I am Stephen Justin from Sydney Australia. I rang you in your morning the 16th July. It was wonderful to speak with you at length and learning about MPE and your Forth background.
I spoke about our Aussie single board computer called the TEC-1
Am wanting to learn and develop forth apps on it with a “tethered” method. The ram is limited at between 2 to 14k . The ROM is 4k split in half with a switch so each image is 2k. The circuit can be modified to fix this to 4k, but other address lines will need to move.
The current group is; https://www.facebook.com/groups/623556744820045/
Also the blue “learn more” button on the FB page sends to a spreadsheet with links, https://docs.google.com/spreadsheets/d/196W4LSZB3WT3BBj0CI_23vvdlKwxeybq7q1GpcKLlhA/edit#gid=0

The old group is; https://www.facebook.com/groups/AusVintage/
Other links
https://github.com/tec1group/TEC-1
https://github.com/jhlagado/TEC-1
https://github.com/jhlagado/firth
my git; https://github.com/SteveJustin1963 full of learning ideas for forth
Circuit is in in issue 14;
https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/talking_electronics_14.pdf
I made a cct here as well,; https://easyeda.com/editor#id=f83d6e4345f549a7bd7ee7b231e8b4e3
Looking at your web page the compiler is
		
Z80/Z180/84Cxx
Excellent 8 bit performance; easy to expand memory, interesting EZ80 cores
Order code - XC180/60


Could not find a link to download XC180/60.
Ill prepare a working TEC-1 with a serial port on it for you.
Anyway look forward to your help and training package
Regards
Stephen Justin
+61 418234590
Sydney Australia


00000000000000000000000000000000000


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

JOhn
Let me know if you need more help on Forth. When I implemented Firth I was still pretty much a beginner in the language. 

I'm currently working on an updated and I think better version of Forth to run on the Z80. The goal with a little help on the hardware side from Craig Jones is a practical Forth development system.

sj
Mon 8-6-2011
12:04 PM
i looked at ur zeforth, compiles to 4.5k, wow almost fits.

https://github.com/jhlagado/zeforth


jh
it's coming along. I'm not sure what the size is, I think a bit more than that. I'm aiming at 8K because even 4K is a little squeezy. this will be a more complete Forth than Firth although I may mix more of the code between the two projects to get the right mix.
John sent Yesterday at 1:14 PM
you should be able to read the zeforth more easily, this is an adaptation of a pattern developed by Hanson Ting (a Forth giant ) called eForth. you can read his book Zen and the Forth language where he lays out eForth for the 8086 processor
John sent Yesterday at 1:14 PM
it's a free PDF, don't ever buy books on Forth (there are scammers repackaging free forth documents and charging money for them 😡)
John sent Yesterday at 1:14 PM
I do have a feeling that you can write a smaller Forth like language for the z80 but that's a future project. I have a few ideas, not as small as STABLE or SIMPL but more capable.
John sent Yesterday at 1:14 PM
my plan is for a series of posts on how zeforth works in the tec-1 group because there's not enough Forth talk in that group! 😁 but not until I've got it running on real hardware. Nothing abstract or simulated.

sj
u are such an awesome man!! yes forth chat is needed in our group. when combined with a little hardware were off.  if we had a four command forth. ie read write run asm that concats between : ; i can throw projects into the group.
You sent Yesterday at 1:23 PM
 
jh
yeah a Forth style assembler is really needed. they exist, normal assembler is so under powered when compared with Forth but forth is really just a fancy macro system really. I need to think about that a bit more.

sj
awsome. im all for this creative retro. analysis, splitting the z80 atom. all the best things were invented 50+ years ago, including us. ohhh macros. just got a shiver lol. but ur right. it amazing how fancy the assembler syntax gets and its parallel forth universe buddy.
You sent Yesterday at 1:41 PM
the 3 dimensional asm universe plus the firth macro dimention and worm hole concatenation.
You sent Yesterday at 1:43 PM
the four command forth would be stripped firth and add asm inline? its like subtractive programmy?
You sent Yesterday at 1:44 PM
i found out the other day the out() can out put three bytes simultaneously on data and addresses lines

jh 
yes that's one of those z80 instructions. we tend to still only use the 8080 approach. we've had a few years to learn the z80 extensions (45 years! 😅). there are a lot of things like that. 

One of the tedious things about assembly for the z80 is that it has over 700 instruction really do all that much. you could imagine a series of Forth compile time words that worked more like this

( add two numbers n n -- n )
: + C! add ;

or something. I need to think about this a bit more.

