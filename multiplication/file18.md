---
💎: 3
🚀: 19
🔨: multiplication 
📂: zones
---

# Multiplication Zones (19-30)

{% include list.liquid all=true %}

## Assigning a lexer

By prime hexagon we can see that the number seven (7), hold the power to make the prime spin remain on the track. This power is then transfered to twelve (12) spins. 

[![Structure: Minor Hexagons](https://user-images.githubusercontent.com/8466209/253148724-8dffc1e4-e2a9-478e-ae13-7bb1c0303406.png)](https://www.eq19.com/addition/#structure-minor-hexagons)

So basically  there is a power transformation between an addition of 3 and 4 to 7 in to their multiplication in to 12 where this 7 will be treated as one of their member.

***(11 x 7) + 13 x (6 + 1) = 24 x 7 = 168***

```
  #8 |----------- 5® --------|------------ 7® --------------|
     |  1  |---------------- 77 = 4² + 5² + 6² -------------|
-----+-----|-----+---+---+---+---+---+---+---+----+----+----+
 repo| {1} | {2} | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |{12}| 1,77=11x7
-----+-----|-----+---+---+---+---+---+---+---+----+----+----+
 user|  7  |  -  | - | - | - | 7 | 8 | - | - |  8 |  8 |  3 |
-----+-----|-----+---+---+---+---+---+---+---+----+----+----+ 7,78=13x6
 main|  -  |  9  | 7 | 9 | 6 | - | - | 8 | 5 |  - |  - |  - |
-----+-----|-----+---+---+---+---+---+---+---+----+----+----+
               Δ | Δ             |                       Δ  |   Δ
              Φ17|Φ29            |                     96-99|  168
                 |--- A,T,G,C ---|                          |   └── 77
                 Δ    2x2 = 4x   |-------  2x3 = 6x  -------|   └── 78
                {98}                                        |   └── 13
```

Therefore the 12 will consist of 11 groups runner and 1 profile of the transformation. We collect them in [18 gists](https://gist.github.com/eq19) as below.

```scss
$ gh api -H "${HEADER}" /users/eq19/gists --jq '.[].url'

https://api.github.com/gists/e9832026b5b78f694e4ad22c3eb6c3ef 18 grammar 36
https://api.github.com/gists/e84a0961dc7636c01d5953d19d65e30a 17 syntax
https://api.github.com/gists/dc30497160f3389546d177da901537d9 16 parser
https://api.github.com/gists/b9f901cda16e8a11dd24ee6b677ca288 15 lexer
https://api.github.com/gists/765ddc69e339079a5a64b56c1d46e00f 14 feed
https://api.github.com/gists/f78d4470250720fb18111165564d555f 13 maps 30
                                                           --------
https://api.github.com/gists/4ffc4d02579d5cfd336a553c6da2f267 12 group11 77
https://api.github.com/gists/80c8098f16f3e6ca06893b17a02d910e 11 group10
https://api.github.com/gists/b541275ab7deda356feef32d600e44d8 10 group9
https://api.github.com/gists/6e2fcc2138be6fb68839a3ede32f0525 9 group8
https://api.github.com/gists/f21abd90f8d471390aad23d6ecc90d6d 8 group7
https://api.github.com/gists/6c89c3b0f109e0ead561a452720d1ebf 7 group6
https://api.github.com/gists/f1af4317b619154719546e615aaa2155 6 group5
https://api.github.com/gists/54600a56d20163c2da8910dd804ec406 5 group4
https://api.github.com/gists/8cab5e72d52ecb338a2f2187082a1699 4 group3
https://api.github.com/gists/88d09204b2e5986237bd66d062406fde 3 group2
https://api.github.com/gists/b32915925d9d365e2e9351f0c4ed786e 2 group1
https://api.github.com/gists/0ce5848f7ad62dc46dedfaa430069857 1 eq19/* 37
```

By the prime hexagon the 19th spin is touching back to the first node. So the workflow will be proceeded as bilateral way:

```scss
https://api.github.com/gists/4ffc4d02579d5cfd336a553c6da2f267 12 group11 77
https://api.github.com/gists/80c8098f16f3e6ca06893b17a02d910e 11 group10
https://api.github.com/gists/b541275ab7deda356feef32d600e44d8 10 group9
https://api.github.com/gists/6e2fcc2138be6fb68839a3ede32f0525 9 group8
https://api.github.com/gists/f21abd90f8d471390aad23d6ecc90d6d 8 group7
https://api.github.com/gists/6c89c3b0f109e0ead561a452720d1ebf 7 group6
https://api.github.com/gists/f1af4317b619154719546e615aaa2155 6 group5
https://api.github.com/gists/54600a56d20163c2da8910dd804ec406 5 group4
https://api.github.com/gists/8cab5e72d52ecb338a2f2187082a1699 4 group3
https://api.github.com/gists/88d09204b2e5986237bd66d062406fde 3 group2
https://api.github.com/gists/b32915925d9d365e2e9351f0c4ed786e 2 group1
https://api.github.com/gists/0ce5848f7ad62dc46dedfaa430069857 1 eq19/* 1
-------- bilateral
https://github.com/eq19/eq19.github.io/wiki                   19 identity 37
https://api.github.com/gists/e9832026b5b78f694e4ad22c3eb6c3ef 18 grammar
https://api.github.com/gists/e84a0961dc7636c01d5953d19d65e30a 17 syntax
https://api.github.com/gists/dc30497160f3389546d177da901537d9 16 parser
https://api.github.com/gists/b9f901cda16e8a11dd24ee6b677ca288 15 lexer
https://api.github.com/gists/765ddc69e339079a5a64b56c1d46e00f 14 feed
https://api.github.com/gists/f78d4470250720fb18111165564d555f 13 maps 30
```

## Orbital structure

![](https://user-images.githubusercontent.com/8466209/199381132-1c2beef1-d8a1-4bdf-8e11-37c71c5aaa39.png)

```note
Cell types are interesting, but they simply reflect a ***modulo 6 view of numbers***.  More interesting are the six internal hexagons within the Prime Hexagon.  Like the Prime Hexagon, they are newly discovered.   The minor hexagons form solely from the order, and type, of primes along the number line _([HexSpin](https://www.hexspin.com/minor-hexagons/))_.
```

[![Proof of Confinement](https://github.com/eq19/eq19.github.io/assets/8466209/ad0a0dc3-9f4d-4fb3-8a59-4c798fbe7bf7)](https://www.hexspin.com/proof-of-confinement/)

This scheme will become the orbit as 7 days (sun) and 12 months (moon) so the cinfiguration is end up like this:

```scss
https://api.github.com/gists/f78d4470250720fb18111165564d555f 13 maps 1
https://api.github.com/gists/765ddc69e339079a5a64b56c1d46e00f 14 feed
https://api.github.com/gists/b9f901cda16e8a11dd24ee6b677ca288 15 lexer
https://api.github.com/gists/dc30497160f3389546d177da901537d9 16 parser
https://api.github.com/gists/e84a0961dc7636c01d5953d19d65e30a 17 syntax
https://api.github.com/gists/e9832026b5b78f694e4ad22c3eb6c3ef 18 grammar
https://github.com/eq19/eq19.github.io.wiki                   19 identity 37
7 days (sun)
-------- bilateral 9 sums
12 months (moon)
https://api.github.com/gists/0ce5848f7ad62dc46dedfaa430069857 1 eq19/* 1
https://api.github.com/gists/b32915925d9d365e2e9351f0c4ed786e 2 group1
https://api.github.com/gists/88d09204b2e5986237bd66d062406fde 3 group2
https://api.github.com/gists/8cab5e72d52ecb338a2f2187082a1699 4 group3
https://api.github.com/gists/54600a56d20163c2da8910dd804ec406 5 group4
https://api.github.com/gists/f1af4317b619154719546e615aaa2155 6 group5
https://api.github.com/gists/6c89c3b0f109e0ead561a452720d1ebf 7 group6
https://api.github.com/gists/f21abd90f8d471390aad23d6ecc90d6d 8 group7
https://api.github.com/gists/6e2fcc2138be6fb68839a3ede32f0525 9 group8
https://api.github.com/gists/b541275ab7deda356feef32d600e44d8 10 group9
https://api.github.com/gists/80c8098f16f3e6ca06893b17a02d910e 11 group10
https://api.github.com/gists/4ffc4d02579d5cfd336a553c6da2f267 12 group11 77
```

Gists are actually Git repositories, which means that you can fork or clone any gist, even if you aren't the original author.

```scss
#!/usr/bin/env bash

rm -rf /tmp/workdir

WIKI=https://github.com/$2/$1.wiki.git
BASE=https://github.com/eq19/eq19.github.io.wiki.git

git ls-remote ${WIKI} > /dev/null 2>&1
git clone $([ $? == 0 ] && echo $WIKI || echo $BASE) /tmp/workdir
mv -f /tmp/workdir/Home.md /tmp/workdir/README.md

gh gist clone 0ce5848f7ad62dc46dedfaa430069857 /tmp/workdir/addition
mv -f /tmp/workdir/file01.md /tmp/workdir/addition/README.md

mv -f /tmp/workdir/identition/file32.md /tmp/workdir/identition/README.md
gh gist clone b32915925d9d365e2e9351f0c4ed786e /tmp/workdir/identition/folder1
gh gist clone 88d09204b2e5986237bd66d062406fde /tmp/workdir/identition/folder2
gh gist clone 8cab5e72d52ecb338a2f2187082a1699 /tmp/workdir/identition/folder3
gh gist clone 54600a56d20163c2da8910dd804ec406 /tmp/workdir/identition/folder4
gh gist clone f1af4317b619154719546e615aaa2155 /tmp/workdir/identition/folder5
gh gist clone 6c89c3b0f109e0ead561a452720d1ebf /tmp/workdir/identition/folder6
gh gist clone f21abd90f8d471390aad23d6ecc90d6d /tmp/workdir/identition/folder7
gh gist clone 6e2fcc2138be6fb68839a3ede32f0525 /tmp/workdir/identition/folder8
gh gist clone b541275ab7deda356feef32d600e44d8 /tmp/workdir/identition/folder9
gh gist clone 80c8098f16f3e6ca06893b17a02d910e /tmp/workdir/identition/folder10
gh gist clone 4ffc4d02579d5cfd336a553c6da2f267 /tmp/workdir/identition/folder11

mv -f /tmp/workdir/multiplication/file18.md /tmp/workdir/multiplication/README.md
mv -f /tmp/workdir/exponentiation/file31.md /tmp/workdir/exponentiation/README.md

gh gist clone f78d4470250720fb18111165564d555f /tmp/workdir/exponentiation/folder13
gh gist clone 765ddc69e339079a5a64b56c1d46e00f /tmp/workdir/exponentiation/folder14
gh gist clone b9f901cda16e8a11dd24ee6b677ca288 /tmp/workdir/exponentiation/folder15
gh gist clone dc30497160f3389546d177da901537d9 /tmp/workdir/exponentiation/folder16
gh gist clone e84a0961dc7636c01d5953d19d65e30a /tmp/workdir/exponentiation/folder17
gh gist clone e9832026b5b78f694e4ad22c3eb6c3ef /tmp/workdir/exponentiation/folder18

find /tmp/workdir -type d -name .git -prune -exec rm -rf {} \;
```

Here we can see that the transformation from 7 to 12 is actually started from the prime 13. So the power of 7 is transfered to 77 by the prime pair 11 and 13. By observing more detail we spread the power of 7.

## Minor Hexagons

[![6 minor hexagons](https://user-images.githubusercontent.com/8466209/226644534-00cf4fe3-04f9-4b28-8a8b-674bcf4bd585.png)](https://www.hexspin.com/minor-hexagons/)

Within [a cycle](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#true-prime-pairs) this scheme would generate the [prime platform](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#primes-platform) which is performing ***the rank of 10 shapes*** starting with the primes 2,3,5,7. Via the [11 partitions](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-%CE%B419-vs-18-scenario) as the lexer and [13 frames](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-power-of-168-vs-618) as the parser we do a [recombination](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#scheme-139) to build the [grammar](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-prime-recycling-%CE%B6s) in 6 periods.

```note
We color-code the six hexagons, identifying patterns in key number sequences, including the ***Fibonacci sequence***, powers of two and three, and power of pi. For the series of consecutive powers of pi, we have found that no two fall within the same six-cell hexagon. We have computed this for pi^32, which has less than a 1/400 chance of occurring randomly _([GitHub: kaustubhcs/prime-hexagon](https://github.com/kaustubhcs/prime-hexagon#prime-hexagon))_.
```

![image](https://github.com/eq19/eq19.github.io/assets/36441664/535999f4-a60a-4eb7-9c2f-560d682530b5)

The implementation from addition folder 1 will be exposed by the exponentiation folder 7 meanwhile the folder 12 of multiplication goes to identition zone of 11 folders.

***168 + 329 + 289 - 619 - 30 - 30 - 5 = 786 - 619 - 65 = 102***

[![exponentiation zones](https://user-images.githubusercontent.com/8466209/200024664-afc433a0-5f7f-4ec1-9bfc-77d672817fed.png)](https://eq19.com/exponentiation/)

So they are `4 folders (1, 7, 11, 12)` remain inviolable by the gist.
