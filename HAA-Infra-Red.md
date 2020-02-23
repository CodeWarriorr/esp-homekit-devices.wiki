Since version 1.5.0 HAA has been able to control infra-red (IR) devices.
In order to do this the HAA accessory must have an infra-red transmitter.

Examples of devices that have infra-red transmitters are:

**Put some examples here**

Alternatively look at some examples of the Web of how to add an IR transmitter
to an accessory.

**Put some web links here**

To understand more about infra-red transmissions and how they are used to
control devices around the home refer to the following sites for more
information:
- [Remote Central](http://www.remotecentral.com)
- [Consumer IR](https://en.wikipedia.org/wiki/Consumer_IR)

# How HAA supports infra-red control

IR commands consist of groups of infra-red light pulses sent sequentially.
These pulses are split into `marks` and `spaces`. With `marks` being the period
where infra-red light is transmitted and `spaces` being the period where no
infra-red light is transmitted.
A `mark` consists of an alternating burst of infra-red light where the
light is pulsed on & off at a particular frequency.
The most common frequency used by IR transmitters is 38KHz.

Manufacturers often define an IR protocol for their equipment.
This protocol defines what a `mark` consists of and the duration of
`marks` & `spaces`. Sony TV remotes use the Sony Control-S protocol for instance.
For more details on IR data formats checkout this
[Vishay](http://www.vishay.com/docs/80071/dataform.pdf) document or this
[IR Remote Control Theory](https://www.sbprojects.net/knowledge/ir/index.php)
document.

HAA supports IR control by  enabling the specification of either `RAW`
or `Protocol` formats for the data to be transmitted.
A `RAW` format defines the code to send as an exact replica of a captured
signal. An [HAA IR Capture Tool](TBD) is provided for enabling the capture
of remote control codes using an IR receiver hooked up to an HAA accessory.
A `Protocol` format defines the infra-red sequence exactly how the manufacturer
intended the codes to be sent.

## RAW Mode

In `RAW` mode the code is sent exactly as captured using the
[HAA IR Capture Tool](TBD).
Transmitting the raw captured data is not recommended because you are using a
copy of the signal and the quality of the captured signal may be degraded. Use
it only if you are unable to decipher the protocol being used by the equipment.
`RAW` mode also uses a lot more flash storage to hold the definition of the
codes as you require 2 characters for each `mark` or `space` sequence.

<!-- TODO: Add the captured image 1 -->
<!--
I created a table in the Wiki to convert timings to HAA format (2 characters): https://github.com/RavenSystem/esp-homekit-devices/wiki/HAA-IR-Encoder-Table

Seeing that table, you can figure how HAA RAW Code is written:
+ 3550 = Ht
-1677 = -1675 (rounded to 0 or 5) = DC
+500 = AQ
etc..
-->

## Protocol Mode

TBD
<!--
Protocol is when you create an IR protocol to send IR commands. This is the way to work for all IR receivers. All IR commands of a device (TV, A/C, etc…) use the same protocol.

IR Protocol has 4 fields:
- Header: defined by first mark (+) and space (-).
- Bit 0.
- Bit 1.
- Footer: defined by last mark (+).

Bit 0 and 1 must be decoded manually by user, seeing RAW code times. Here you can see them with a captured code from a Panasonic TV remote (Power on/off button):

Blue: Header.
Purple: Footer.
Red: Bit 0
Green: Bit 1

You can swap bit 0 and 1, because is mot important which will be each of them.

Header mark has a value of 3550 = Ht
Header space has a value of 1677. 1675 = DC

Bit 0 has marks from 490 to 510, so we can take a time of 500. Using HAA Table, 500 = AQ
Bit 0 has spaces from 360 to 365, so we can take a time of 365. Using HAA Table, 365 = 0?

Bit 1 has marks from 490 to 510, so we can take a time of 500. Using HAA Table, 500 = AQ
Bit 1 has spaces from 1240 to 1260, so we can take a time of 1250. Using HAA Table, 1250 = CA

Footer mark has a value of 473. 470 = AK

HAA protocol is a string with this format: "p":"HHHH00001111FF"

HHHH = Header mark and space.
0000 = Bit 0 mark and space.
1111 = Bit 1 mark and space.
FF = Footer mark.

Then, protocol from example is: "p":"HtDCAQ0?AQCAAK”
And it will be the same for all commands.

Now we are going to encode command to send.
Header and footer are sent automatically. Then, left to tell to HAA how to send Bit 0 and bit 1.

The numbers of bit 0 to send in a row are represented by a lowercase letter, and bit 1 by an uppercase.

You can see this table: https://github.com/RavenSystem/esp-homekit-devices/wiki/HAA-IR-Protocol-Times-Table

At first place, we must send 1 bit 0, then we will write: a
Second place, we must send 1 bit 1, then we will write: A
Then, we must send 11 bit 0. We will write: k
1 bit 1: A
9 bit 0: i
…

An the final code is: "c":"aAkAiAhAaDbAaDaA"

-->