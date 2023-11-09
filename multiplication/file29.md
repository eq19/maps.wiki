---
💎: 29
🔨: runner
📂: intro
---
# Runners (spin 11)

The five (5) of integer number partitions shows a profound connection between the most fundamental numbers in mathematics as it also links ***the five (5) fundamental mathematical constants***:<br><br>(1) The number 1, the ***multiplicative identity***,<br>(2) The number i, ***the imaginary unit*** of the complex numbers.<br>![image](https://user-images.githubusercontent.com/8466209/222681901-b8d2a6a4-6959-4544-b66a-74eb3efde4c1.png)<br>(3) The number π = 3.1415..., the fundamental ***circle constant***, and<br><br>![Pi-unrolled-720](https://user-images.githubusercontent.com/8466209/222678426-29cfb16e-dca2-43eb-bd59-ff893e126a0a.gif)<br><br>(4) The number e = 2.718..., also known as ***Euler's number***, which occurs widely in mathematical analysis.<br><br>![image](https://user-images.githubusercontent.com/8466209/222675476-d80e0ce8-ee1b-442c-9810-f98e29ba6961.png)<br><br>(5) Furthermore, the equation is given in the form of an expression ***set equal to zero***, the number 0, as the ***additive identity*** which is common practice in several areas of mathematics.<br>
>Euler's identity is a special case of Euler's formula ***e<sup>ix</sup> = cos x + i sin x*** when evaluated for ***x = π***, In addition, it is directly used in a proof that ***π is transcendental***, which implies the impossibility of squaring the circle. _([Wikipedia](https://en.wikipedia.org/wiki/Euler%27s_identity))_<br><br>[![Euler's identity](https://user-images.githubusercontent.com/8466209/219020102-60b526fd-273d-4c6d-8997-06254bdc5625.png)](https://en.wikipedia.org/wiki/Euler%27s_identity)

It is stated by _[DE102011101032A9](https://patents.google.com/patent/DE102011101032A9/en)_ that using Euler's identity, the [MEC30 standard](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef#eulers-identity) is more accurately than a measurement. The distribution of prime numbers is a central point of study in _[number theory](https://en.wikipedia.org/wiki/Number_theory)_. So let's start from there.

## Rational Objects


```
Sub  | i  |  β  | f   
=======+====+=====+=======  ===   ===   ===   ===   ===   ===
 1:1:0 | 1  |   1 | 2 {71}   1     1     |     |     |     |
-------+----+-----+-------  ---   ---    |     |     |     |
 1:2:1 | 2  |   2 | 3 {71}         |     |     |     |     |
-------+----+-----+----            |     |     |     |     |
*1:2:2 | 3  |   3 |                |     |     |     |     |
-------+----+-----+----            |     |     |     |     |
*1:3:3 | 4  |   4 |                |     |     |     |     |  
-------+----+-----+----            |     |     |     |     |
 1:3:4 | 5  |   5 |                |     |     |     |     |
-------+----+-----+----            9     1‘    |    Δ100   |
*1:3:5 | 6  |   6 |                |     |     |     |     |
-------+----+-----+----            |     |     |     |     |
*1:4:6 | 7  |   7 |                |     |     |     |     |
-------+----+-----+----            |     |     |     |     |
 1:4:7 | 8  |   8 |                |     |     |     |     |
-------+----+-----+----            |     |     |     |     |
*1:4:8 |{9} |   9 | 15 = 9 + 6 √   |     |     |     |     | ← 15 ✓
-------+----+-----+----            |     |     |     |     |
*1:4:9 |{10}|  10 | 19 = 9 + 10 √  |     |     |     |     |
=======+====+=====+====           ===   ---    1"   ---    |
 2:1:0 | 11 |  20 | 20 = 19 + log 10 √   |     |     |     |
-------+----+-----+----                  |     |     |     |
 2:2:1 | 12 |  30 |                      |     |     |     |
-------+----+-----+----                  |     |     |     |
*2:2:2 | 13 |  40 |                      |     |     |     |
-------+----+-----+----                  |     |     |     |
*2:3:3 | 14 |  50 |                      |     |     |     |
-------+----+-----+----                  |     |     |     |
 2:3:4 | 15 |  60 |                      9‘    |   Δ200  Δ600
-------+----+-----+----                  |     |     |     |
*2:3:5 | 16 |  70 |                      |     |     |     |
-------+----+-----+----                  |     |     |     |
*2:4:6 | 17 |  80 |                      |     |     |     |
-------+----+-----+----                  |     |     |     |
 2:4:7 |{18}|  90 | 32 = 26 + 6 √        |     |     |     |← 32 = 31 + ∆1✓
-------+----+-----+----                  |     |     |     |
*2:4:8 |{19}| 100 | 36 = 26 + 10 √       |     |     |     |
=======+====+=====+====                 ===   ---   ---    |
*2:4:9 | 20 | 200 | 38 = 36 + log 100 √        |     |     |
-------+----+-----+----                        |     |     |
 3:1:0 | 21 | 300 |                            |     |     |
-------+----+-----+----                        |     |     |
 3:2:1 | 22 | 400 |                            |     |     |
-------+----+-----+----                        |     |     |
*3:2:2 | 23 | 500 |                            |     |     |
-------+----+-----+----                        |     |     |
*3:3:3 | 24 | 600 |                            9"  Δ300    |
-------+----+-----+----                        |     |     |
 3:3:4 | 25 | 700 |                            |     |     |
-------+----+-----+----                        |     |     |
*3:3:5 | 26 | 800 |                            |     |     |
-------+----+-----+----                        |     |     |
*3:4:6 | 27 | 900 | 46 = 40 + 6 √              |     |     |← 46 = 45 + ∆1 ✓
-------+----+-----+----                        |     |     |
 3:4:7 |{28}|1000 | 50 = 68 - 18 = 40 + 10 √   |     |     |
=======+====+=====+====                       ===  ====  ----
*3:4:8 |{29}|2000 | 68 = 71 - log 1000 √           Δ600  Δ300
=======+====+=====+====                                  ====
 3:4:9 |{30}|3000 |{71}                                  Δ900   
```