# Some tricks I've found over time

The original contents of this readme (except for linked images that are still owned by their respective owners) is public domain where possible. And if licensing is required, it may be licensed under the MIT, NewBSD, ISC, Zlib, MIT0 or CC0 licenses.

## Links and Libraries

### Useful single-file header libraries

Included are the URLs directly to the headers themselves.  You can "Copy Link Location" then `wget` or `curl` it into where you need it.

Single-file-header only libraries are intended to make it easy to add funcitonality to a C project without extra build steps and most of the time come with zero dependencies.

The pattern is typically:

In one .c file in your project:
```
#define PACKAGE_IMPLEMENTATION
#include "package.h"
```

Note: if you are doing this _from_ a header file, be sure to `#undef PACKAGE_IMPLEMENTATION` afterwards.

If you need the header file to use it in other .c files in your project, just include the package, directly.

```
#include "package.h"
```

Note that some header-only libraries are actually .c files.  But that's ok, you can just `#include` the c file in your code.

| Name/Package/Page | Description | File/URL |
| --- | --- | --- |
| [stb](https://github.com/nothings/stb/) | Easily write .bmp, .png, .tga, .jpeg files from C | [stb_image_write.h](https://raw.githubusercontent.com/nothings/stb/master/stb_image_write.h) |
| [stb](https://github.com/nothings/stb/) | Load .ttf files and get raster pixel data | [stb_truetype.h](https://raw.githubusercontent.com/nothings/stb/master/stb_truetype.h) |
| [stb](https://github.com/nothings/stb/) | Load .png, .pnm, .jpg, .bmp, .psd, .tga, .gif, .hdr, and .pic files | [stb_image.h](https://raw.githubusercontent.com/nothings/stb/master/stb_image.h) |
| [olive.c](https://github.com/tsoding/olive.c) | Tiny graphics library for working on pixel buffers | [olive.c](https://raw.githubusercontent.com/tsoding/olive.c/master/olive.c) |
| [frog_utf.h](https://github.com/Joshua-Ashton/frog_utf/blob/master/frog_utf.h) | Utilities for converting between characters, UTF-8, UCS, etc. | [frog_utf](https://github.com/Joshua-Ashton/frog_utf) |
| [gifenc](https://github.com/lecram/gifenc) | Create .gif animations from raw frame data | [gifenc.c](https://raw.githubusercontent.com/lecram/gifenc/refs/heads/master/gifenc.c), [gifenc.h](https://raw.githubusercontent.com/lecram/gifenc/refs/heads/master/gifenc.h) |

Single-file headers I wrote:

| Name/Package/Page | Description | File/URL |
| --- | --- | --- |
| [rawdraw](https://github.com/cnlohr/rawdraw) | Window / opengl context creation, input management on many platforms (like SDL but 1/1000th the size) good for Android, Linux, Windows, Web | [rawdraw_sf.h](https://raw.githubusercontent.com/cntools/rawdraw/master/rawdraw_sf.h) |
| [hufftreegen_sf](https://github.com/cnlohr/cntools) | Create huffman trees of bitstreams, and the means to decode them | [hufftreegen.h](https://raw.githubusercontent.com/cnlohr/cntools/master/hufftreegen_sf/hufftreegen.h) |
| [cnrbtree](https://github.com/cnlohr/cntools/tree/master/cnrbtree) | Arbitrary header-only (with macro magic) red-black tree | [cnrbtree.h](https://raw.githubusercontent.com/cnlohr/cntools/master/cnrbtree/cnrbtree.h) |
| [cnhash](https://github.com/cnlohr/cntools/tree/master/cnhash) | C Hash table/map implementation | [cnrbtree.h](https://raw.githubusercontent.com/cnlohr/cntools/master/cnhash/cnhash.h) |
| [mini-rv32ima](https://github.com/cnlohr/mini-rv32ima) | Header-only RISC-V Emulator capable of booting nommu linux | [mini-rv32ima.h](https://github.com/cnlohr/mini-rv32ima/blob/master/mini-rv32ima/mini-rv32ima.h) |
| [heatshrink-sfh](https://github.com/cnlohr/heatshrink-sfh) | Very stripped down implementation of the heatshrink LVSS decompression algorithm | [heatshrink_sf.h](https://raw.githubusercontent.com/cnlohr/heatshrink-sfh/master/heatshrink_sf.h) |
| [rtgz-tinf-util](https://github.com/cnlohr/rtgz-tinf-util) | Custom deflate decompressor, and custom compressor for targeting tiny decode windows | [tinf_sf.h](https://raw.githubusercontent.com/cnlohr/rtgz-tinf-util/master/tinf_sf.h) |
| [csgp4](https://github.com/cnlohr/csgp4) | SGP4 Orbital Mechanics Header-Only file (portable to HLSL) for computing satellite positions at times | [csgp4.h](https://raw.githubusercontent.com/cnlohr/csgp4/master/csgp4.h) |

Great things to copy-paste from

| Name/Package/Page | Description | File/URL |
| --- | --- | --- |
| [chacha20 basic implementation](https://gist.github.com/cleverca22/6255d1a637714c4147f2430bdd397506) | chacha2.0 symmetric block cypher basic c reference by cleverca22 | [chacha20.c](https://gist.githubusercontent.com/cleverca22/6255d1a637714c4147f2430bdd397506/raw/4247a5d76f1bde5fd14bb8420475c516a1d97d24/main.c) |

### Links to other neat documents

 * [dwillmore's bit math](https://github.com/dwillmore/bitmath)
 * [Stanford bit twiddling hacks](https://graphics.stanford.edu/~seander/bithacks.html)
 * [Code to accompany Hacker's Delight 2nd Edition by Henry S Warren.] https://github.com/hcs0/Hackers-Delight/tree/master Contains:
   * 2D Bit Transposes
   * Next-number-with-same-number-of-ones-bits
   * Very clever square root code
   * Bit Reversals
   * Count one's
   * etc... 
 * [cnlohr's assembly notes](https://github.com/cnlohr/assembly-notes)
 * [hexagon math grids and equations for how to work with hexagons](https://www.redblobgames.com/grids/hexagons/)

## Concepts

### Optimization

"Premature optimization is the root of all evil." - Donald Knuth

But keep in mind when Knuth wrote books, most of the time he wrote them in assembly, so I think his definition and our definition of "premature" optimization are drastically different.

CNLohr's correllary "... but there's nothing wrong with writing your code clearly in ways that are easy for the compiler to make things fast.  Just don't excessively sacrifice readability or maintainability for it unless you need to."

#### [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law)

![Optimization consideration](https://github.com/user-attachments/assets/c9874fe4-576e-4197-901a-32076246d351)

When you optimize a program, you can only speed up the overall program by at most the amount of time the program spends doing the thing you are optimizing.

So, be sure to profile before you spend any serious time optimizing.

Amdah's law is usually used as an excuse to not optimize things unless a significant amount of perf is spent doing that thing.  But, in reality, by making other things more optimized, it can put pressure on the parts that would not have gotten attention before to be faster, because as portions of a system become optimized, the un-optimized portions of the application now take up a porportionally larger amount of time.

#### CNLohr's Order-Of-Optimization

1. Is there some algebraic way to simplify your problem?
2. Is there some structural or algorithmic way to simplify/optimize your problem?
3. Can you shrink the bloat surrounding how much data you are carrying around everywhere (See this [cppcon 2017 talk by Chandler Carruth](https://www.youtube.com/watch?v=2EWejmkKlxs)?  Can your approach be data-oriented?
4. Is there some fundamental way you can use C differently to solve your problem, or is the compiler doing extra work that you don't need (i.e. avoiding extra function calls, etc.).  For instance if the compiler is doing checks that aren't needed.  You may want to look at the .lst file from your compiler, or put some code into [godbolt.org](https://godbolt.org/).
5. Is there a way to apply LUTs or some sort of dynamic programming or caching approach?
6. Can you convert some part of your problem to do clever things like popcnt, leading/trailing zero/one count, parallel deposit/extract? I.e. all the tricks on [Stanford Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html) or [Hacker's Delight](https://github.com/hcs0/Hackers-Delight) ... Or potentially use intrinsics, like `clz` `cpop` `ctz`, etc.
7. Can you vectorize your problem? I.e. does it have structure that you can parallelize with __m256 (or m512) / Vector256<byte>?
8. Is there something the compiler doesn't understand how to optimize about your problem.  If so, you can sometimes resole this with asm volatile. (See [my Hackaday 2022 talk](https://www.youtube.com/watch?v=Gelf0AyVGy4) or [my page on assembly optimization in C](https://github.com/cnlohr/assembly-notes))
9. You find that you know best and the compiler doesn't.  You give up and rewrite the function in a .S file.  (But crib all the good parts the compiler found from godbolt.org)

Threading can happen anywhere from 1 to 9 depending on your use case, for instance if you just need to do something quick and dirty, threading might be first.  But, keep in mind it doesn't "buy you" anything, in that if you are going nowhere fast.  You'll still be going nowhere.  Just faster.

#### Quirky things to know about optimization

1. Try to use native sizes for parameters instead of the smallest type where reasonable.  For instance, on many architectures using `uint8_t` paramters instead of `int` will frequently result in larger binaries and no benefit, because to use `uint8_t` it must mask off bits.

#### When your code explodes and you don't know why (under different optimization levels)

1. Try running in `valgrind` fixing all previous errors.
2. Try turning on allll warnings `-Wall -Wextra -pedantic`
3. Use the address sanitizer `-fsanitize=address,undefined`
4. See if your behaviour changes when you use `-fno-strict-aliasing`
5. You can see if your compiler has `-fsanitize=type`

(It's always strict aliasing UB (undefined behaviour), look up type punning)

It's important to note that both GCC and Clang, when seeing UB will sometimes optimize code away that they really should not.  It can be tricky to see when they trigger UB checks.

If it is type punning there are two approaches that _might_ work.

You can try using this macro to pun types in a safe way.
```c
#define RBTREEPUN(to, from, value) \
	 ((union { \
		 to x; \
		 from y; \
	 }){.y = value}).x
```

Or you can in a more secure way use type unions to force acceptable behaviour. 

```c
typedef struct
{
	int a;
	int b;
} my_base_thing;

typedef union
{ \
		my_base_thing g; 
		struct {
			int a;
			int b;
			int c;
		}
} my_abstracted_thing; \
```
And you can safely say:

```c
my_abstracted_thing * a = (my_abstracted_thing*)s;
a->c;
```

or typecast back with:
```c
my_base_thing * b = &a->g;
```
### Two's complement

All modern comptuers store numbers in [two's complement](https://en.wikipedia.org/wiki/Two%27s_complement).  Basically for unsigned numbers, you can binary count up.

For an 8-bit number (like a `uint8_t`):
```
  0 = 00000000
  1 = 00000001
  2 = 00000010
  3 = 00000011
    ...
254 = 11111110
255 = 11111111
```
So, when you overflow, you go from 255 back to 0.

For signed numbers, the MSB (most significant bit) indicates if the number is negative, so you get:
```
   0 = 00000000
     ...
 127 = 01111111
     ...
-128 = 10000000
     ...
  -1 = 11111111
```
So, counting goes 0, 1, 2, 3 ... 127, -128, -127, -126, ... -2, -1, 0.

This means:
 1. There is one more negative number than positive numbers.
 2. 0 is just all 0's.
 3. If you typecast an unsigned number that is >128 to a signed number, it will become negative.

For sign-extension, compilers can automatically fill out a sign.  For instance:

```
	int8_t i = -127;              // 0b10000001
	int j = i;                    // 0b11111111111111111111111110000001
	// j is still -126, even though the compiler had to fill out a lot more 1's in the beginning.
```

There are times when you will want to use other non-8-bit-values for numbers.  You can also force sign extension in these situations.

```
	int32_t k = 0b1011; // -5 in 4-bit, but k=13
	k = (k << (32-4) >> (32-4));
	// k is now -5.
```

Depending on the type size, you have different constraints. Here is a quick table for different values:

| bits | Signed Minimum | Signed Maximum | Unsigned Minimum | Unsigned Maximum |
| --- | --- | --- | --- | --- |
|  4  | -8 | 7 | 0 | 15 |
|  8  | -128 | 127 | 0 | 256 |
|  16 | -32,768 | 32,767 | 0 | 65,535 |
|  24 | -8,388,608 | 8,388,608 | 0 | 16,777,216 |
|  32 | -2,147,483,648 | 2,147,483,647 | 0 | 4,294,967,296 |
|  64 | -9.223372037×10¹⁸ | 9.223372037×10¹⁸ | 0 | 1.844674407×10¹⁹ |

### Floating-point representation

[IEEE754](https://en.wikipedia.org/wiki/IEEE_754) is a way of representing numerical values in 32- or 64- bits (`float` or `double`) so that you don't need to deal with all the fixed point stuff outlined in [Fixed Point Math](#fixed-point-math). It does this by using something like [Scientific Notation](https://en.wikipedia.org/wiki/Scientific_notation). 

But, instead of using base-10, it uses binary.  So it has a sign (plus or minus), an exponent (8 bits) and a mantissa (23 bits), or 1/11/52 for `double`-precision floating pint.

A float value is organized as follows (each letter represents 1 bit, the S (or sign) bit is the most significant bit).

`SEEEEEEEEMMMMMMMMMMMMMMMMMMMMMMM`

So, for instance, it can represent small numbers with precision, like 0.0001 and 0.00010001, but, if you are using a number like 10000.0, and try to add 0.000001, it will still be 10000.0.  This is called 'floating point error'.

It gets worse with bigger numbers, for instance, if you take 16777214.0f (2^24-2), and add 1, you get 16777215.0f, if you add 1 again, you get 16777216.0f, but if you take that and add 1, you still get `16777214.0f`.  You can add 1 an unlimited number of times, but it will still be the same number.  It doesn't increase until you add 2 to it.

Many smaller processors do not have hardware support for floating-ppint, and if you use `float` on an AVR, it's going to emulate all the float values in software with integer math, which will cause it to go VERY slowly, and use a LOT of flash, one alternative is to use the afore-mentioned [Fixed Point Math](#fixed-point-math).  And even on processors or systems like GPUs with `double` prcision hardware, they will run much slower.

### This table from hackingcpp.com

![https://hackingcpp.com/cs/number_representations.png](https://hackingcpp.com/cs/number_representations.png)


### BAMs

BAMs are a way of representing rotations that effectively use natural integer overflows, as well as fully utilizing a binary space, which is great for storing or transmitting rotations.  There is no standard for how many bits BAMs use to encode rotation, but using fewer bits will make for chunkier rotations.

The idea is you split a circule of rotation up into equal-rotation segments equal to the number if discrete values your type can represent.  For instance, if you made it so you can define 256 unique rotations amounts, you would say the rotation goes from "0 to 255 BAMs".  

BAMs work the exact same in signed and unsighed numbers.  For instance, a circle from `0 to 255 BAMs` if converted to an `int8_t` would go from -128 to 127 BAMs.  Conveniently, wrapping over from 127 to -128 BAMs, the rotation expressed by -128 BAMs is identical to that of 128 BAMs.  So you can typecast freely.

Computationally, BAMs are very powerful because normal wrap-around logic, such as given one angle, 15°, what is the difference in angle to 300°?  Normally you'd need to check if you wrapped over 360°, then subtract 360°, etc.  But with BAMs, you can just subtract, and typecast.  Say 15 BAMs to 250 BAMs?  `(int8_t)(15-250) = 21`  or `(int8_t)(250-15) = -21`.  

### Clock Timestamp Wrapping

There are a lot of "rollover" bugs in coding clocks and time deltas, but conveniently, two's complement overflow behavior makes it possible to very easily use, for instance, 32-bit clock timestamps in situations where they will wrap around without any special or tricky handling logic.

This is especially useful in situations with a systick counter likein many ARM and RISC-V processors.  Instead of altering the timer value, you can always look relative. 

The principle is you use three different types:

```c
typedef int32_t timestamp; // Do this so the default delta behavior is handled well.
typedef int32_t relative_timestamp;
typedef uint32_t elapsed_time;  // Used for getting extra headroom, as it can represent a time space of twice as large.
```

Operations you will need to perform:

Check if an event has passed:

```c
timestamp now = GetCurrentTimestamp();
timestamp target_time = some_other_time;
if( now - target_time > 0 )
{
	// The event has now passed, do something at this time.
}
```

Get time since an event has happened.

```c
elapsed_time elapsed = GetCurrentTimestamp() - some_other_timestamp;
// elapsed is total time between two events
```

Typical rule-of-thumb numbers:

| What | Maximum Represented Delta Time |
| --- | --- |
| Microseconds, int32_t | 35 minutes |
| Microseconds, uint32_t | 71 minutes |
| Milliseconds, int32_t | 24.85 days |
| Milliseconds, uint32_t | [49.7 days](https://news.ycombinator.com/item?id=28340101) |
| Seconds, int32_t | 68 years [Serious issues may happen on January 19, 2038](https://en.wikipedia.org/wiki/Year_2038_problem) |
| Seconds, uint32_t | 136 years |

Please note, that if you follow rules above this table, there is no ill effect from wraparound.

And for precision numbers, if you represent a timestamp as a `float`, after 1.5 days, the time quanta becomes about 10ms.

### Unicode

While historically, the need for multiple charsets was handled by replacing existing charsets, which caused [mojibake](https://en.wikipedia.org/wiki/Mojibake), in early 1992 UTF-16 was introduced which allowed for the repesentation for many new chars (though it is still limited in implementations that only support UCS-2).  This was adopted by platforms such as java, javascript and C# for string representation.

UTF can use variable-length codepoints, where as UCS is fixed-length codepoints. UCS-4 is identical to UTF-32. But, UCS-2 cannot represent as many characters as UTF-16. One other note is some people will convert unicode to UTF-32 or UCS-4 so that it is easier to count characters.  Or more specifically, each grapheme.

Wikipedia uses the following string as an [example](https://en.wikipedia.org/wiki/Character_encoding): "ab̲c𐐀" where it uses (U+0332 ̲ COMBINING LOW LINE) to modify "b" as well as an extended char "𐐀". It is 4 characters: a, b̲, c, 𐐀.  But, 5 graphemes: a, b, _, c, 𐐀.  This means it is represented by 5 unicode code points U+0061, U+0062, U+0332, U+0063, U+10400.  If you encode it as UTF-32/UCS-32 using the following codes: 0x00000061, 0x00000062, 0x00000332, 0x00000063, 0x00010400.  But it would take six UTF-16 characters to represent: 0x0061, 0x0062, 0x0332, 0x0063, 0xD801, 0xDC00.  Or, nine bytes: 0x61, 0x62, 0xCC, 0xB2, 0x63, 0xF0, 0x90, 0x90, 0x80

UTF-8 was developed which allows for treating all strings as strings of 8-bit characters, while representing the whole space. This has unfortunately caused a divergence in computing where many systems continue to use UTF-16 (or UCS-2), instead of UTF-8.  UTF-8 can represent regular latin chars as a single-byte.  For more exotic characters, it can use multiple bytes to represent all 1,112,064 possible code points.

There is one major note here.  With UTF-8, the number of characters represented in a string is different from the naive `strlen` of a string.  For this reason, for dealing with unicode strings, where you care about the number of characters, you will need to use a library like to compute length of string, which can be done using a library like [frog_utf](https://github.com/Joshua-Ashton/frog_utf).

UTF-8 uses multiple bytes to represent individual code points in the following way (from [wikipedia](https://en.wikipedia.org/wiki/UTF-8)):

| First code point | Last code point | Byte 1 | Byte 2 | Byte 3 | Byte 4 |
| -- | -- | -- | -- | -- | -- |
| U+0000 | U+007F | 0xxxxxxx | N/A |
| U+0080 | U+07FF | 110xxxxx | 10xxxxxx | N/A |
| U+0800 | U+FFFF | 1110xxxx | 10xxxxxx | 10xxxxxx | N/A |
| U+010000 | U+10FFFF | 11110xxx | 10xxxxxx | 10xxxxxx | 10xxxxxx |

In general UTF-8 has few if any serious downsides, and in the opinion of the editor UTF-8 is the only serious contender for charsets moving forward, unless you are specifically operating within a dead ecosystem.  There is a more in-depth discussion here: [utf8everywhere.org](https://utf8everywhere.org/).


### TODO

 * Licenses
 * Thread-Safe Queues
 * Heap/Stack/Global memory.
 * Virtual Clocks
 * Sampling Rates / Bandwidth
 * Compression Algos (LZSS + Huffman + VPX)
 * Maybe something else complex numbers.
 * High Level View of Cryptography (Hashing + Signing + ECC/DH + Symmetric)
 * https://austinhenley.com/blog/cosine.html
 * Complex phasor explaination
 * Kicad board layout defaults.
 * This Kahan trick for avoiding precision problems with floats:  https://pharr.org/matt/blog/2019/11/03/difference-of-floats
 * Magnet Wire Bodge Wire Trick
 * Useful relationships
  * ENOB to bits
  * RMS / P-P
  * Power
  * Capacitance
  * Inductance

## Embedded / C

### Read the MSB of an 8-, 16-, 32- or 64-bit number.

You don't need to xor by some massive number and shift down, you can just abuse signed math.

For instance with int64_t.
```c
unsigned msb = ((int64_t)value) < 0;
```

# In Place Swap Two Numbers Without Third Register

```c
x = x xor y
y = x xor y
x = x xor y
```

Or in c
```c
x = x ^ y;
y = x ^ y;
x = x ^ y;
```

### Rand

There are two common library mechanisms for doing rand.  Depending on your system a different one will be more useful than the other: [musl rand() change](https://github.com/dolthub/musl/commit/c79cd27e9e81eb5e223728094f1233ee2fc12dda).

```c
static unsigned seed;

int rand(void)
{
	return (seed = (seed+1) * 1103515245 + 12345 - 1)+1 & 0x7fffffff;
}
```

vs

```c
static uint64_t seed;

int rand(void)
{
	seed = 6364136223846793005ULL*seed + 1;
	return seed>>33;
}
```

Be sensitive to consider your architecture specific need here.

Another example is using a [Linear Feedback Shift Register](https://en.wikipedia.org/wiki/Linear-feedback_shift_register) to compute random noise, which has some very interesting numerical properties.  Such as containing a well behaved pattern that repeats only on the period and only reproduces bit-wise substrings with optimal entropy.  It does have one major drawback, in that the data does not appear to be white noise when reading the uint32_t's.  While it gives you every one of the 2^32-1 outputs, it will apper correlated.

```c
uint32_t lfsr = 0xACEA1EACU; // Any non-zero start value will do.
void srand( uint32_t s ) { if( !s ) s = 1; lfsr = s; } // State can't be 0.
uint32_t rand()
{
 	unsigned msb = (int32_t) lfsr < 0;
	lfsr <<= 1;
	if (msb) lfsr ^= 0x5E000001;
	return lfsr;
}
```

Or if you're in a situation where `&1` is faster, you can run the LFSR forwards.

```c
uint32_t rand()
{
 	unsigned lsb = lfsr & 1;
	lfsr >>= 1;
	if (lsb) lfsr ^= 0x8000007A;
	return lfsr;
}
```
Please note, that the individual returned values are heavily correlated, as they are constantly decaying downward.  If you want good random data take the LSB of the output of the above function.


For shaders, two great options are [hashwithoutsine](https://www.shadertoy.com/view/4djSRW), the [HLSL implementation of it](https://github.com/cnlohr/shadertrixx/blob/main/Assets/cnlohr/Shaders/hashwithoutsine/hashwithoutsine.cginc) and [texture assisted noise](https://github.com/cnlohr/shadertrixx/tree/main/Assets/cnlohr/Shaders/tanoise) from Toocanzs. 


### Fast Approximate Integer Square Root

First, get the approximate square root from the next power-of-2, then refine it.

```c
int apsqrt( int i )
{
	if( i == 0 ) return 0;
	int x = 1<<( ( 32 - __builtin_clz(i) )/2);
	x = (x + i/x)/2;
	x = (x + i/x)/2;
//	x = (x + i/x)/2; //May be needed depending on how precise you want. (Below graph is without this line or line above)
	// All 3 bring you to code accurate within 1 code value for all of uint32_t
	return x;
}
```
![apsqrt](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/apsqrt.png?raw=true)

### Fast Binary-Shift (no-multiply) IIR filter

If you need an IIR to compute a high or low-pass filter on your data, here is a solution that gives it to you with just a "running average" state.

This is an IIR filter, which means that as time goes on old values matter less and less.

You will need to tune IIR_AMOUNT to your liking, higher values will be more damped, lower values will be faster to respond.

For removing DC offset, or computing high-pass, take your value, and subtract the filtered value.

```c
	#define IIR_AMOUNT 8
	static int ifilt; // Accumulates the average.

	// Note, the ifilt average will be (1<<IIR_AMOUNT)*average, so
	// if IIR_AMOUNT is 8 and you are using values > 255, and ifilt
	// is a uint16_t, then, it will OVERFLOW.

	int v = rand() % 1000;
	ifilt = ifilt + v - (ifilt>>IIR_AMOUNT);


	int filtered_value = ifilt>>IIR_AMOUNT;
```
![ifilt](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/ifilt.png?raw=true)


### Finding the center of a peak looking at discrete bins

Sometimes if you have a discrete series you may want to find the "center" of a signal causing it.  This is particularly useful when looking at DFT bins, a touch sensor. Or, trying to find an impulse.  In general this works very well with normal distributions, but can work with any distribution that is symmetric, or even vaguely symmetric.

You can search the list of entries to find the tallest peak, then once found, look at the peak to the left and right.  You can then use the following formula to say "The center is *d* below the highest cell" or "The center is *d* above the highest cell"

```c
int n = the highest value in a local data set;
float lowercell = data[n-1];
float center = data[n];
float uppercell = data[n+1];
float d = (uppercell-lowercell)*0.5/min( uppercell-center, lowercell-center );
```

![powercenter](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/powercenter.png?raw=true)

:warning: This does not handle if there are multiple peaks or multipath.  You would need to find the other peaks and find your specific situation to subtract out other peaks from the data, with their distribtuion, then re-run to find additional peaks.  Additionally, only center sources that have a distinct hill can be found, mathematically (not just this method).

### Fixed Point Math

So, you want to do math, and you feel like you want to use floating point.  Maybe you don't.  Fixed point math gives you MORE accuracy with the same number of bits, and
in most situations (especially embedded, even when the processor has an FPU) goes faster than floating point math.

Here is a demo program showing many principles of fixed point math:

```c
#include <stdio.h>

void SumDemo()
{
	// Assumed a fixed point of 16-bits . 16-bits
	int a = 132345;  // 2.019424438 (number / 65536 (or 2^16))
	int b = 7491;    // 0.114303589

	int sum = a + b;
	printf( "Sum: %f\n", sum/65536.0 ); //2.133728 (correct)
}

void ProductDemoPrecise()
{
	// When multiplying fixed point numbers, shift the
	// result down by 16 to get your final answer in the
	// same fixed-point system you're in.

	int a = 132345;  // 2.019424438
	int b = 7491;    // 0.114303589

	int product = (a * b + 32768)>>16;

	// Adding 32768 fixes rounding, but most of the time you
	// don't actually need it.

	printf( "Product: %f\n", product/65536.0 ); //0.230820 (correct)
}

void ProductDemoOverflow()
{
	int a = 132345;  // 2.019424438
	int big_b = 4442414; //67.785858154
	int product2 = (a * big_b)>>16; // This will overflow.

	printf( "Product 2: %f\n", product2/65536.0 ); //-0.111588 (WRONG!)

	// At the cost of a tiny bit of imprecision, you can shift down before.
	int product3 = (a>>8) * (big_b>>8);

	// You can tune where the >>'s go, as long as they add up to 16
	// and no one calculation overflows.

	printf( "Product 3: %f\n", product3/65536.0 ); //136.629456 (Correct)
}

void FixedNatural()
{
	int a = 132345;  // 2.019424438
	int multiplyby = 18;

	int product = a * multiplyby;

	//36.349640 (correct)
	printf( "Product of Fixed + Natural = %f\n", product / 65536.0 );
}

void Division()
{
	// Division is exactly like multiplication just in reverse.
	int a = 132345;  // 2.019424438
	int b = 7491;    // 0.114303589
	int division = ((a<<12) / (b>>4));

	// Try to:
	//  1 - avoid overflows
	//  2 - maximize the precision of the numerator
	//  3 - shifts must add up to 16 (numerator is +, denominator is -)

	printf( "Division: %f\n", division/65536.0 ); // 17.674072 (Close)
}

int main()
{
	SumDemo();
	ProductDemoPrecise();
	ProductDemoOverflow();
	FixedNatural();
	Division();
}
```

## DSP

### IIR Filtering

Everyone loves complicated filtering, but if you want to do something like:
 * Filter a noisy signal
 * Make a UI item smoothly

Fyi lerp() here is: `lerp( a, b, t )` `a * (1-t) + a * t`

Where a is a value you keep, it's your filtered value.  Then b is the input value.

Using LERP to do good noise / motion IIR filtering:
 * https://twitter.com/evil_arev/status/1128062338156900353
 * Slow/Lumpy: `a = lerp( a, b, 0.1f)`
 * Fast/Noisy: `a = lerp( a, b, 0.9f)`
 * Adaptive: `a = lerp( a, b, k*(abs(a-b)))`

Time-invariant IIR Lerp for smooth motion in a framerate-dependent way.
 * constant = how quickly you approach the value
 * coeff = exp( -unity_DeltaTime * constant );
 * coeff is very close to one for small timesteps, farther for bigger timesteps, so...
 * `a = lerp( b, a, coeff )`

You can see a comparison with some other filters here: https://www.shadertoy.com/view/NlcXWM including
 * A 1€ filter (These are cool, as they are kind of adaptive)
 * A proper adaptive filter
 * This basic filter outlined above.

### Goertzel's Sinewave

A lot of times, you will want to use a sinewave, or need to do DFT for specific tone.

And sin/cos may not be fast.  Well, good news, goertzels is to the rescue.  You can
generate a sin/cos without any sin or cos!

Note that in the below sample, the power will be 0, because the sample is 1.0, so it
is treated as a "DC offset" and thus gets nulled out.

Also, goertzels does not need to compute an I and a Q to detect power.

Note that you can store the "coeff" in a table for lookup, it is fixed per the frequency you are observing.

```c
#include <stdio.h>
#include <math.h>

int main()
{
	const float omegaPerSample = 0.015708; // pi / 200
	const int numSamples = 400; // enough to go from 0 to 2pi

	float coeff = 2 * cos( omegaPerSample );
	int i;

	// TRICKY: When you want a sinewave, initialize with omegaPerSample.  This
	// is crucial.  The initial state will have massive consequences.
	float sprev = omegaPerSample;
	float sprev2 = 0;
	for( i = 0; i < numSamples; i++ )
	{
		// If you wanted to do a DFT, set SAMPLE to your incoming sample.
		float SAMPLE = 1.0;

		// Here is where the magic happens.
		float s = SAMPLE + coeff * sprev - sprev2;
		sprev2 = sprev;
		sprev = s;
		printf( "%f\n", s ); 
	}

	// For DFT, your power will be:
	float power = sprev*sprev + sprev2*sprev2 - (coeff * sprev * sprev2);
	printf( "%f\n", power );
}
```
![goertzels0](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/goertzels0.png?raw=true)

### Goertzel's DFT

Below is an example using Goertzel's Algorithm to extract the phase and magnitude of a sinewave of an incoming signal, against a specific target frequency. If you think this is magical, that makes two of us.

This is performing a DFT.  If all you are looking for is a single value, DFTs are massively faster than FFTs.

It is important to remember that the sprev, and sprev2 contain sufficient information to reconstruct the real and imaginary values from the input signal.  So it is fundamentally performing both a cosine and sine transform simultaneously.

```c
#include <stdio.h>
#include <math.h>

int main()
{
	const float omegaPerSample = 0.015708; // pi / 200
	const int numSamples = 400; // enough to go from 0 to 2pi

	for( float phase = 0; phase < 3.1415926*2.0; phase += 0.01 )
	{
		float coeff = 2 * cos( omegaPerSample );
		int i;

		// TRICKY: When you want a sinewave, initialize with omegaPerSample.  This
		// is crucial.  The initial state will have massive consequences.
		float sprev = omegaPerSample;
		float sprev2 = 0;
		for( i = 0; i < numSamples; i++ )
		{
			// If you wanted to do a DFT, set SAMPLE to your incoming sample.
			float SAMPLE = sin( phase + i * omegaPerSample );

			// Here is where the magic happens.
			float s = SAMPLE + coeff * sprev - sprev2;
			sprev2 = sprev;
			sprev = s;
		}

		// For DFT, your power will be:
		float power = sprev*sprev + sprev2*sprev2 - (coeff * sprev * sprev2);
		//printf( "Power: %f\n", power );

		float coeff_s = 2 * sin( omegaPerSample );
		double rR = 0.5 * coeff   * sprev - sprev2;
		double rI = 0.5 * coeff_s * sprev;
		printf( "%f,%f\n", rR, rI);
	}
}
```

![goertzels1](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/goertzels1.png?raw=true)

This has been codified into a Google Sheets worksheet, [here](https://docs.google.com/spreadsheets/d/1uEJZy0o2NloHmxJm_240LDxhiuzhst_ewG1keyGCG-A/edit?usp=sharing)

## Willmore's complex rotation

You can instead convert your sin/cos into a complex number and use complex multiplication to rotate it.  The nice part about this is you get a very clean sin and cos output and it is pretty stable numerically.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define FRACT 8

typedef struct {
        float r,i;
} cpl;

cpl cmul(cpl a, cpl b){
        cpl rval;
        rval.r = a.r * b.r - a.i * b.i;
        rval.i = a.r * b.i + a.i * b.r;
        return rval;
}

void main(){
        cpl a,b;

        a.r = 1;
        a.i = 0;
        b.r = cosf(M_PI / FRACT / 2);
        b.i = sinf(M_PI / FRACT / 2);
        for(int i=0; i < FRACT; i++){
                a = cmul(a, b);
                printf("%f, %f\n", a.r, a.i);
        }
        exit(0);
}
```

## Sources for clever sinusoidal calculations

Someone pointed out the webstite here: https://amycoders.org/tutorials/sintables.html

THIS SECTION OF TEXT IS COPIED FROM that website, wholesale.  If there is any issue with this, please reach out to me and I will remove it from here but it is was of such importance I felt it was crucial not to be lost.

Sinetable Calculation v1.1, Sinustable calculations by Azure
> ## Sinustable calculations by Azure 
> Calculating sinus-tables can be quite useful in some cases - for example in 4k or 40k intros when you are in a lack of diskspace and cant afford saving some extra kilobytes of tables. Also in other programs some runtime-calculated sinus-tables might be useful. And last but not least programming a sinus-table generator is a nice challange.
> 
> This article covers the maths of some algorithms to calculate sinus-tables. No code is given. You should be able to implement it byself. Following methods are covered:
> * Taylor series
> * Extrapolation using trigonometrical addition theorems
> * The harmonical oscilator approach.
> * Another Algebraic approach
> * Fix by nao
> 
> Of course there are more methods to generate a sinus-list. Like the cordic-algorithm, some tweaked bresenham circle-algorithms etc.. But these are the most handy ones. If you are thinking about them it is no problem for you to generate a sinus table within a few bytes.
>
> Addition: Nao pointed out, that with a little additional tweak it is possible to improve the accuracy of the last two approaches a lot. (They are accurate now).
>
> ## The Taylor-Series
>
> The Taylor series for the sinus-function, or in this special case a MacLaurin series, is quite easy to use. Its a function. Everything you need to do is to insert the disired angle into the function f(x) and you get sin(x).
>
> Here we go:
>
> `f(x)=x - x^3/3! + x^5/5! -.... + x^(4k+1)/(4k+1)! - x^(4k+3)/(4k+3)!+...`
>
> The more elements you add, the more accurate the approximation of sin(x) is getting. x^7 or x^9 is already quite accurate.
>
> Please note, that k!=1*2*3...k (faculty). 5!=1*2*3*4*5=120 for example.
>
> So just use this and your sinustable-generator will work fine:
>
> `f(x)=x - x^3/6 + x^5/120 - x^7/5040` with `x` `[-pi;pi]`
>
> ## Extrapolation Using Trigonometrical Addition Theorems
>
> This algorithm is using a totally different approach. It is generating the sinus-table recursively out of the first two values of the sinus-table and a given stepwidth. (well actually a cosinus - table in this case. But that is almost the same).
>
> Trigonometric addition theorems:
>
>  (1) `cos(a+c) =cos(a)*cos(c) - sin(a)*sin(b)`
>  (2) `cos(a-c) =cos(a)*cos(c) + sin(a)*sin(b)`
>
> forms into:
>  (3) `sin(a)*sin(b) =cos(a-c) - cos(a)*cos(c)`
> 
> inserting 3) into 1) gives the final equation: `cos(a+c) =2*cos(a)*cos(c) - cos(a-c)`
>
> This equation makes recursive sinustable calculation possible. how ? easy:
>
> `f(x)=2*const*f(x-1) - f(x-2)`
> 
> So everything we need now are the first two values of the sinus (cosinus) list. f(0)=cos(0)=1 and f(1)=cos(c). Also the constant const is needed. It is const=cos(c)=f(1)."c" is the stepwidth of the sinus-list.
>
> With the usage of this algorithm really short sinustable generators are possible. But you have to take care of the accuracy. (14bit integer is NOT enough for a 1024 entry table)
>
> ## The Harmonical Oscilator Approach
>
> This algorithm is also calculating the sinus-table recursively. But it is using a totally different approach, than the trigonometric algorithm. The origins of this equations are to be found in the physic and differental algebra. They describe the energy balance of a hormonical oscilator in a closed system. - Well I dont want to bore you with facts like that.
> 
> Here is the derivation:
> 
> Assumption: `f(x+d)=f(x)+d*f'(x)` with `d>0`
>
> This isnt mathematically 100% correct, it is only an approximation. But still accurate enough for our purposes - and quite handy.
> 
> Since we want to calculate sinus we set:f(x)=sin(x) d is the stepwidth of the sinus table we want to generate.
>
> `sin(x+d)=sin(x)+d*cos(x)`
>
> we derive the whole equation and multiply with d:
>
> `d*cos(x+d)=d*cos(x)-d*d*sin(x)`
>
> 1) `sin(x+d) = sin(x) + d*cos(x)`
> 2) `d*cos(x+d) =d*cos(x) - d*d*sin(x)`
>
> now we have got two equations, which complete each other to a recursive function to calculate sinus.
> 
> `a' = a + b`
> `b' = b - a*d^2`
>
> Fixed version: (read below)
> 
> `a' = a + b`
> `b' = b - d^2*a'`
>
> The starting value of a is: sin(0)=0
> 
> The starting value of b is: cos(0)*d=1*d
>
> Well and then we also need the constant d^2
> This algorithm seems to be a little bit easier to handle than the trigonometric one when it comes to integer implementation. Well - the more accurate the calculations are , the later the function will degenerate.
btw. this calculation can also be applied to a 2d-array with some additional blurring - you will get nice water waves out of it :)
>
> ## Another Algebraic Approach
>
> This algorithm is very similar to the harmonical oscilator approach. But it has the advantage, that both sinus and cosinus are calculated at the same time. Some people used it in the circlecompo. So I thought I should also add it here..
>
> Assumption:
>
> * `f(x+d)=f(x)+d*f'(x)`
> * `f'(x+d)=f'(x)+d*f''(x) with d>0`
>
> Now we set: f(x)=sin(x) - thus f'(x)=cos(x) and f''(x)=-sin(x). Using this facts we can change the equations a bit.
>
> * `f(x+d)=f(x)+d*f'(x)`
> * `f'(x+d)=f'(x)-d*f(x)`
>
> This gives us a nice recursive formula calculating both sin(x)=f(x) and cos(x)=f'(x):
>
> * `a' = a + d * b`
> * `b' = b - d *a`
> 
> Fixed version: (read below)
>
> * `a' = a + d * b`
> * `b' = b - d *a'`
>
> The starting value of a is: sin(0)=0
> The starting value of b is: cos(0)=1
> Well and then we also need the constant d, which is the stepwidth.
>
> ## Fix by Nao
> 
> This is a little additional tweak to improve the accuracy of the last two approaches.
> Lets start :
> * `a' = a + b*d`
> * `b' = b - d*a`
>
> associated matrix (A) is:
>
> * `| 1 -d | = A`
> * `| d 1 |`
>
> `Det(A)= 1 + d^2`
> 
> now...we expected an orthogonal matrix, that have determinant equal to 1 or -1.
> 
> Let's say, in physic words, that this matrix don't keep 'energy' constant. In fact, area covered by rotation, increase, and we obtain a spiral instead a circle.
> 
> Now, i rewrote A, with a little correction:
>
> * `| 1 d | = A`
> * `| -d (1-d^2) |`
>
> `Det(A) = 1 - d^2 +d^2 = 1`
>
> OK..now the matrix is (real) correct, but what about new formulas?
>
> * `a' = a + b*d`
> * `b' = -d*a + b - b*d^2`
>
> AHHH..new ones are quite odd!
>
> But, let try to substitute a' instead a in OLD b' formula:
>
> * `b' = -d*a + b - b*d^2`
> 
> WOW! exactly like new b' calculus, then we have:
> 
> * `a' = a + b*d`
> * `b' = b - a'*d`
>

## Linux and Development

### My program segfaulted, why?

Use the following command:

```sh
coredumpctl gdb
bt
```

To get a backtrace of the most recently crashed program.

### How do I run in gdb with command-line parameters

```sh
gdb --args ./my_program my_arguments
```

### What system calls is a random executable making?

Use strace, you can start it like `strace {command}` - and it will then output a summary of all system calls to >2. 

You can connect strace to an already running process with `strace -p {pid number} -f`

### I'd like to keep a program running after disconnect.

Use `screen` (or tmux, but I prefer screen).

`screen command-line` or `screen bash` then run your command.  Or if you just want to launch it and forget it, i.e. if using `/etc/rc.local` then use `screen -AmdS screen_name comamnd`.

To detach from inside a screen, `ctrl+a` then `ctrl+x`, to exit, `ctrl+a` then `ctrl+k`.

To re-attach to a screen that is running use `screen -x` - if there are multiple screens, you can use `screen -x screen_name` note that you can partial match `screen_name`

### I want to see the thread priorities of the threads on my processes and filter by a name

gotchufam
```sh
ps -a -T -e -o pid,tid,cls,rtprio,pri,nice,pcpu,comm,cmd | grep what_to_filter_by
```

### I want to get a raw deflate (zlib but without the header) file.  How do I do that?

```sh
cat <your file> | gzip -9 | dd bs=1 skip=10 | head -c -8
````

### My keyboard keys sometimes stick in Linux because I am doing weird things with deskflow/synergy/barrier and/or wacky HID USB things

```
DISPLAY=:0 xdotool keyup Shift_L Shift_R Control_L Control_R Meta_L Meta_R Alt_L Alt_R Super_L Super_R Hyper_L Hyper_R ISO_Level2_Latch ISO_Level3_Shift ISO_Level3_Latch ISO_Level3_Lock ISO_Level5_ShiftISO_Level5_Latch ISO_Level5_Lock 204
```

### I want to monitor my system temps but fast

```
watch --interval=0.1 sensors
```

### I want to see the current frequency all of my CPUs are running at

```
watch -n.1 "grep \"^[c]pu MHz\" /proc/cpuinfo"
```

### I want to stress test my CPU

```
stress -c 12
```

### I want to extract images from a PDF file?

Using pdfimages;

Make a folder and do:

```sh
pdfimages -all slvaeb5.pdf /tmp/images/
```

### I want to back up all of my github repositories

```sh
#!/bin/bash

gh repo list ####### --limit 4000 | while read -r repo _; do
  gh repo clone "$repo" "$repo" -- --recurse-submodules
done
```

Replace ###### with your github username.


### FFMPEG

#### Splitting a video and audio into separate files (And merging)

```sh
ffmpeg -i input_file.mp4 -an -c:v copy video-noaudio.mp4 -vn -c:a copy audioout.mp4
ffmpeg -i video.m4a -i video-noaudio.mp4 -c:v copy -c:a copy -map 0 -map 1 new_audio.mp4
```

### How do I Makefile?

A basic Makefile would be:

```make
all : test

test : test.c
	gcc -o test test.c

clean :
	rm -rf test
```

Makefiles are just:

```makefile
thing_you_make : things needed to make it
	commands you execute to
	make the thing
```

There are some shortcuts in Makefiles.  Like:

 * `$@` replace with `thing_you_make`
 * `$^` replace with `things needed to make it`
 * `$<` replace with `things` (or the first thing in the things needed).

That's honestly all you need to know for now.

From from @OwenTheProgrammer, "My makefile doesnt recompile if I save header files!"

```makefile
# Get all the header files
INC_FILES = $(wildcard $(INC_DIR)/*.h)
# And add them to some dependency list
something: ... $(INC_FILES)
```

### How to make system calls in C, when programming without a standard library.

You have to make a syscall, but you can use inline assembly to wrap it so that it doesn't have to spend time/effort getting the registers setup correctly.

Be sure to compile with: `gcc -Os -nostdlib -Wl,-e"start" -ffunction-sections -fdata-sections -flto -Wl,--gc-sections` for optimal behavior, also set `start` to be your start function.

```c
#include <asm/unistd.h>      // compile without -m32 for 64 bit call numbers
// In x86_64 only.
// call write( int fd, uint8_t ptr, int length )
asm volatile
(
    "syscall"
    : "=a" (ret)
    //                 EDI      RSI       RDX
    : "0"(__NR_write), "D"(/*fd*/fd), "S"(ptr), "d"(length)
    : "rcx", "r11", "memory"
);
```

Lastly don't forget to exit!
```c
asm volatile
(
    "syscall"
    : "=a" (r)
    //                 EDI  
    : "0"(__NR_exit), "D"(/*fd*/0), "S"(0), "d"(0)
    : "memory"
);
```

## Markdown

Owen the programmer has a really neat guide on how to do lots of cool stuff with Markdown here: [https://github.com/OwenTheProgrammer/Github-Markdown-Features](https://github.com/OwenTheProgrammer/Github-Markdown-Features)


# Electrical Engineering

## Panelizing with The G's panelizing command

edit as needed
```
kikit panelize --layout 'grid; rows: 5; cols: 3; hspace:2mm' --tabs 'fixed; vcount: 1; hcount: 0' --cuts 'vcuts; layer: User.1' --framing 'railstb; width: 6mm; fillet: 2mm' --tooling '3hole; hoffset: 3mm; voffset: 2.5mm; size: 2mm' --fiducials '3fid; hoffset: 7mm; voffset: 2.5mm; coppersize: 3mm; opening: 1.5mm' --post 'millradius: 0.6mm' --text 'simple; text: Panel made on: {date} .; anchor: mt; voffset: 2.5mm; hjustify: center; vjustify:center' ./#######.kicad_pcb ./########_panel.kicad_pcb
```

## Why use bigger capacitors in lieu of smaller MLCC's?

![https://github.com/CDFER/Ceramic-Capacitor-Derating?tab=readme-ov-file](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/capacitors-derate.png?raw=true)

![https://github.com/cnlohr/cnlohr_tricks/blob/master/media/capacitors.png?raw=true](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/capacitors.png?raw=true)

Because smaller capacitors many times will have much, much lower capacitance once you put a DC voltage (bais) across them.

![https://github.com/cnlohr/cnlohr_tricks/blob/master/media/capacitors-esr.png?raw=true](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/capacitors-esr.png?raw=true)

And they typically have much better current carrying + lower ESR.

Find your specific capacitor [here](https://www.samsungsem.com/resources/file/global/support/product_catalog/MLCC.pdf), to get all the data on it.  While this link is for Samsung, most capacitor manufacturers have similar properties.


Even within a given size, and capcitance there can be a huge difference in performance...

<img width="1623" height="1163" alt="image" src="https://github.com/user-attachments/assets/a4c80d4b-41c9-42b5-8a6c-860e57d13e8e" />

## LED's forward voltage changes depending on current and temperature

From this execellent presentation, [here](https://www.ti.com/lit/an/slvaeb5/slvaeb5.pdf?ts=1729743467093), you can use the Vf of an LED to roughly determine its junction (and possibly by extension die) temperature.  For fun and safety. 🤓

![https://github.com/cnlohr/cnlohr_tricks/blob/master/media/LEDTemperatureCurrentGraph2.png?raw=true](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/LEDTemperatureCurrentGraph2.png?raw=true)

![https://github.com/cnlohr/cnlohr_tricks/blob/master/media/LEDTemperatureCurrentGraph.png?raw=true](https://github.com/cnlohr/cnlohr_tricks/blob/master/media/LEDTemperatureCurrentGraph.png?raw=true)

## MLCC aging

When you use bigger MLCC caps, like X5R, Y5V, etc.  The capacitance changes over time.

<img width="350" height="217" alt="G6oADPNbwAUZD2b" src="https://github.com/user-attachments/assets/34ad3e0c-79a2-442e-90d1-876342840eff" />

Be careful.

## Kicad Markdown Guide

![https://github.com/user-attachments/assets/5801bbb7-1619-4f88-9810-9810ea7164e4](https://github.com/user-attachments/assets/5801bbb7-1619-4f88-9810-9810ea7164e4)

## Making PCBs

1. Ingredients:
   a. Use Riston.
   b. Utility Sink
   c. 1.6mm Copper Clad
   d. Sodium Carbonate (Pool pH Balancer)
   e. Potassium or Sodium Hydroxide (doesn't matter which)
   f. Ferric Chloride Liquid (from MG Chemicals)
   g. Glass container big enough for PCBs.
   h. Laser printed transparencies.
   i. Appropriate PPE.
   j. Laminator
   k. Tweezers to peel off film.
   l. 3-in-1 oil.
   m. 50W 380nm LED With focusing Lens and power supply to go with.
3. Clean copper clad with steel wool. And/or Acetone.  Steel wool, if totally clean is really nice.
4. Peel back off Riston.
5. Use COLD water between Riston and copper clad.  If warm, Riston will stick.
6. Apply Riston to copper clad with no gloves on.
7. Leave a thin film of water.
8. Put through laminator.
9. Peel off Plastic (TODO: try without peeling off)
10. Put 3-in-1 oil on Riston top.
11. Put FLIPPED, INVERTED diagram on, ink-down
12. Blast for 30 seconds with my 50W UV 380nm led at about 1' with focusing lens.
13. Draw WARM water in bowl with Sodium Carbonate. About 1 tbsp per 1/4 litre
14. Put PCB in, gently massage with fingers til fully etched.
15. Draw HOT water bath, put 1/4 litre Ferric Chloride in glass container.
16. Put glass container in bath, and PCB in ferric chloride.
17. Ferric Chloride should get warm.
18. Mild rub over surface, but focus on gently rocking the bath back and forth.  
19. When fully etched, remove PCB.
20. Put Waste Ferric Chloride into separate container.  Do not pour down drain.
21. Put Potassium/Sodium Hydroxide in glass container (about 1tbsp per 1/4 liter HOT water)
22. Put PCB in container with the Hydroxide.
23. Rub PCB gently, until all riston falls off.
24. Rinse PCB.
25. Neutralize residual Ferric Chloride waste with Potassium/Sodium Hydroxide mixture.
26. Drain water from basin.
27. Peel film solder mask
28. COLD water on PCB, apply solder mask film.
29. Laminate solder mask.
30. Peel off front of solder mask film.
31. Debatable: 3-in-1 oil, or water on top of film.  Need to rub film to make it less sticky.  Should not peel first???
32. Blast for 30 seconds with 50 W UV 380nm LED at about 1' with focusing lens.
33. Remove transparency.
34. Draw warm water into glass container with Sodium Carbonate 1tbsp per 1/4 litre
35. Put PCB in container, gently rub.
36. Rinse thoroughly when developed. 
37. Blast with 30 seconds with 50W UV 380nm LED again.

