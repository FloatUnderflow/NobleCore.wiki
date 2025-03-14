## Thinking about Architecture

There are a number of things to consider when designing the architecture for the VM. Most important to consider is the target hardware, because that will dictate a number of hard physical limits that will determine the overall design of our VM software.

Our target hardware is the most popular low-power boards produced by Arduino, so we can collate a table of the most popular boards for sale from the official Arduino website in order to see what the most popular micro-processors for these board are:

### Popular Arduino Boards Table

| Arduino Board Name | Processor |
|--------------------|---------|
| Arduino Nano | ATmega328 |
| Arduino Micro | ATmega32U4 | 
| Arduino Leonardo | ATmega32U4 | 
| Arduino Uno R3 | ATmega328P |
| Arduino Mega R3 | ATmega2560 |
| Arduino Zero | ATSAMD21G18, 32-Bit ARM® Cortex® M0+ |
| Arduino GIGA R1 | STM32H747XIH6 |
| Arduino Uno R1 Minima | R7FA4M1AB3CFM#AA0 |

As we can see, most of the lower-end boards listed use a processor from the ATmega family, and the higher-end boards use a variety of 32-bit ARM processors. Further listing the specifications for the lower-end, we can make the following table detailing various hardware limitations and register architecture:

### Popular ATmega Microprocessor Table

| Processor Name | General Purpose Registers | Register Size | RAM | EEPROM | Program Memory |
|----------------|---------------------------|---------------|-----|--------|----------------|
| ATmega328P | 32 | 8 bits | 2048 | 1024 | 32KB |
| ATmega328  | 32 | 8 bits | 2048 | 1024 | 32KB |
| ATmega32U4 | 32 | 8 bits | 2560 | 1024 | 32KB |
| ATmega2560 | 32 | 8 bits | 8192 | 4096 | 256KB |

Unsurprisingly, most of the ATmega processors share a lot in common. Notably, they all have 32 x 8 bit general purpose registers, and a minimum of 2048 bits RAM and 32KB of program memory. If we consider these our hardware maximum bounds we will be able to run our VM on all of the listed processors, so we will start there. If down the road this becomes infeasible we may consider changing hardware targets, but for now we considers these our maximum hardware parameters. 

## VM Architecture

From our research and by matching hardware parameters as closely as possible, the bounds for our register-based VM are as follows: 
- 32 x 8 bit general purpose registers.
- 2048 bits maximum RAM usage at any time, but practically must be as low as possible to provide working memory to VM programs.
- Maximum 32KB program footprint when flashed to hardware devices.

The most likely area of issue with these parameters is keeping a low RAM footprint for the VM, because we need as much free RAM as possible for NobleLang programmers to make use of in their applications. If this proves insurmountable we will consider retargeting, likely to the ATmega2560.

## Implementation Details
While we want any VM implementation to be as fast as possible, the reality is that some efficiency will be lost just by introducing the layer of abstraction that a VM provides. With this in mind (and keeping in mind that we want to enjoy working on this project), we're going to forgo the speed and mental anguish of working in assembly and jump straight to something with a higher level of abstraction and implement our VM in Arduino C++.