---
💎: 2
🚀: 19
🔨: addition
📂: zones
---

# [Addition Zones (1-18)](/addition)

{% include list.liquid all=true %}

```
$True Prime Pairs:
(5,7), (11,13), (17,19)
 
layer | node | sub |  i  |  f
------+------+-----+----------
      |      |     |  1  | 
      |      |  1  +-----+          
      |  1   |     |  2  | (5)
      |      |-----+-----+
      |      |     |  3  |
  1   +------+  2  +-----+----
      |      |     |  4  |
      |      +-----+-----+
      |  2   |     |  5  | (7)
      |      |  3  +-----+
      |      |     |  6  |
------+------+-----+-----+------      } (36)
      |      |     |  7  |
      |      |  4  +-----+
      |  3   |     |  8  | (11)
      |      +-----+-----+
      |      |     |  9  |
  2   +------|  5  +-----+-----
      |      |     |  10 |
      |      |-----+-----+
      |  4   |     |  11 | (13)
      |      |  6  +-----+
      |      |     |  12 |
------+------+-----+-----+------------------
      |      |     |  13 |
      |      |  7  +-----+
      |  5   |     |  14 | (17)
      |      |-----+-----+
      |      |     |  15 |
  3   +------+  8  +-----+-----       } (36)
      |      |     |  16 |
      |      |-----+-----+
      |  6   |     |  17 | (19)
      |      |  9  +-----+
      |      |     |  18 |
------|------|-----+-----+------
```

By prime hexagon we can see that the number seven (7), hold the power to make the prime spin remain on the track. This power is then transfered to twelve (12) spins. 

![image](https://user-images.githubusercontent.com/8466209/253148724-8dffc1e4-e2a9-478e-ae13-7bb1c0303406.png)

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

## Orbital Structure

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

WIKI=https://github.com/${OWNER}/$1.wiki.git
BASE=https://github.com/eq19/eq19.github.io.wiki.git

git ls-remote ${WIKI} > /dev/null 2>&1
git clone $([[ "$?" == 0 ]] && echo $WIKI || echo $BASE) /tmp/workdir
mv -f /tmp/workdir/Home.md /tmp/workdir/README.md

gh gist clone 0ce5848f7ad62dc46dedfaa430069857 /tmp/workdir/addition
mv -f /tmp/workdir/file01.md /tmp/workdir/addition/README.md

gh gist clone 4ffc4d02579d5cfd336a553c6da2f267 /tmp/workdir/multiplication
mv -f /tmp/workdir/file02.md /tmp/workdir/multiplication/README.md

mv -f /tmp/workdir/identition/file04.md /tmp/workdir/identition/README.md
gh gist clone 0ce5848f7ad62dc46dedfaa430069857 /tmp/workdir/identition/folder1
gh gist clone b32915925d9d365e2e9351f0c4ed786e /tmp/workdir/identition/folder2
gh gist clone 88d09204b2e5986237bd66d062406fde /tmp/workdir/identition/folder3
gh gist clone 8cab5e72d52ecb338a2f2187082a1699 /tmp/workdir/identition/folder4
gh gist clone 54600a56d20163c2da8910dd804ec406 /tmp/workdir/identition/folder5
gh gist clone f1af4317b619154719546e615aaa2155 /tmp/workdir/identition/folder6
gh gist clone 6c89c3b0f109e0ead561a452720d1ebf /tmp/workdir/identition/folder7
gh gist clone f21abd90f8d471390aad23d6ecc90d6d /tmp/workdir/identition/folder8
gh gist clone 6e2fcc2138be6fb68839a3ede32f0525 /tmp/workdir/identition/folder9
gh gist clone b541275ab7deda356feef32d600e44d8 /tmp/workdir/identition/folder10
gh gist clone 80c8098f16f3e6ca06893b17a02d910e /tmp/workdir/identition/folder11

mv -f /tmp/workdir/exponentiation/file03.md /tmp/workdir/exponentiation/README.md
gh gist clone f78d4470250720fb18111165564d555f /tmp/workdir/exponentiation/folder13
gh gist clone 765ddc69e339079a5a64b56c1d46e00f /tmp/workdir/exponentiation/folder14
gh gist clone b9f901cda16e8a11dd24ee6b677ca288 /tmp/workdir/exponentiation/folder15
gh gist clone dc30497160f3389546d177da901537d9 /tmp/workdir/exponentiation/folder16
gh gist clone e84a0961dc7636c01d5953d19d65e30a /tmp/workdir/exponentiation/folder17
gh gist clone e9832026b5b78f694e4ad22c3eb6c3ef /tmp/workdir/exponentiation/folder18

find /tmp/workdir -type d -name .git -prune -exec rm -rf {} \;
```

## Orbital Transformation

The nodes is converted from 7 to 77 which is 7 times 11. By the prime pair 11 and 13, the total nodes is involving 1 + 7 + 29 + 77 = 37 + 77 = 114 nodes

```scss
  Δ1 + Δ7 + Δ29  →  | Δ37 + Δ77 = Δ114 = Δ113 + Δ1 → 

     |         1st (Form)          |         2nd (Route)         |         3rd (Channel)       |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 150 | 151| 152| 153| 154| 155| 156| 157| 158| 159| 160| 161| 162| 163| 164| 165| 166| 167| 168|
=====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+
  Δ1 | 19 |  - | 31 | 37 |  - |  - |  - |  - |  - |  - |  - |  - |  - |  - | 103|  - |  - |  - |  
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
  Δ2 | 20 | 26 |  - | 38 |  - |  - |  - |  - |  - | 74 |  - |  - |  - | 98 | 104|  - |  - |  - |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+ 
  Δ3 | 21 | 27 |  - | 39 |  - |  - |  - |  - |  - | 75 |  - |  - |  - | 99 | 105|  - |  - |  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
  Δ4 | 22 | 28 |  - | 40 |  - |  - |  - |  - |  - | 76 |  - |  - |  - | 100|  - |  - |  - |  - |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
  Δ5 | 23 | 29 |  - | 41 |  - |  - |  - |  - |  - | 77 |  - |  - |  - | 101|  - |  - |  - |  - | 
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
  Δ6 | 24 |  - |  - | 42 |  - | 54 |  - |  - | 72 | 78 |  - | 90 | 96 |  - |  - |  - |  - | 114|
=====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+
  Δ7 | 25 |  - |  - | 43 |  - | 55 |  - |  - | 73 | 79 |  - | 91 | 97 |  - |  - |  - |  - |  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
  Δ8 |  - |  - |  - | 44 |  - | 56 |  - |  - |  - | 80 |  - | 92 |  - |  - |  - |  - |  - |  - |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
  Δ9 |  - |  - |  - | 45 |  - | 57 |  - |  - |  - | 81 |  - | 93 |  - |  - |  - |  - |  - |  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ10 |  - |  - |  - | 46 | 52 | 58 |  - | 70 |  - | 82 | 88 | 94 |  - |  - |  - |  - | 112|  - |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ11 |  - |  - |  - | 47 | 53 | 59 |  - | 71 |  - | 83 | 89 | 95 |  - |  - |  - |  - | 113|  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ12 |  - |  - |  - | 48 |  - | 60 | 66 |  - |  - | 84 |  - |  - |  - |  - |  - | 108|  - |  - |
=====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+
 Δ13 |  - |  - |  - | 49 |  - | 61 | 67 |  - |  - | 85 |  - |  - |  - |  - |  - | 109|  - |  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ14 |  - |  - | 32 | 50 |  - | 62 | 68 |  - |  - | 86 |  - |  - |  - |  - |  - | 110|  - |  - |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ15 |  - |  - | 33 | 51 |  - | 63 | 69 |  - |  - | 87 |  - |  - |  - |  - |  - | 111|  - |  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ16 |  - |  - | 34 |  - |  - | 64 |  - |  - |  - |  - |  - |  - |  - | -  | 106|  - |  - |  - |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ17 |  - |  - | 35 |  - |  - | 65 |  - |  - |  - |  - |  - |  - |  - | -  | 107|  - |  - |  - |
     +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
 Δ18 |  - | 30 | 36 |  - |  - |  - |  - |  - |  - |  - |  - |  - | -  | 102|   -|  - |  - |  - |
=====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+====+
  1  |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 | 11 | 12 | 13 | 14 | 15 |  16|  17| 18 | 19 |
-----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
     |       Δ    Δ    Δ           |                     Φ12     |       Δ                   Δ |
           -113 +150 = +37                                             +102 = +139    -113 -114
```

By _[The Δ(19 vs 18) Scenario](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef)_ those three are exactly landed in the ***0's cell*** out of Δ18. See that the sum of 30 and 36 is 66 while the difference between 36 and 102 is also 66.

[![19vs18](https://user-images.githubusercontent.com/8466209/211178117-9a879fd0-163b-442b-87bf-49d76c0b6c50.png)](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef#file-18_feed-md)

As conclution the behaviour of this 7 is happen between the sequence of 30 and 36 while the 12 is happen between the sequence of 36 and 102.

![default](https://user-images.githubusercontent.com/8466209/200024664-afc433a0-5f7f-4ec1-9bfc-77d672817fed.png)

Here we can see that the transformation from 7 to 12 is actually started from the prime 13. So the power of 7 is transfered to 77 by the prime pair 11 and 13. 

By observing more detail we spread the power of 7. 

*****168 + 329 + 289 - 619 - 30 - 30 - 5 = 786 - 619 - 65 = 102*****
