---
💎: 3
🚀: 19
🔨: multiplication 
📂: zones
---

# [Multiplication Zones (19-30)](/multiplication)

{% include list.liquid all=true %}

```note
A Prime Hexagon is formed when integers are sequentially added to a field of tessellating equilateral triangles, where the path of the integers is changed whenever a prime number is encountered. Since prime numbers are never multiples of two or three, all numbers from "2" to infinity are confined within a 24-cell hexagon _([prime-hexagon](https://github.com/kaustubhcs/prime-hexagon#prime-hexagon))_.
```

![Untitled](https://github.com/eq19/eq19.github.io/assets/8466209/b73fec0f-1798-4679-bbc2-ed6060484543)

So basically  there is a power transformation between an addition of 3 and 4 to 7 in to their multiplication in to 12 where this 7 will be treated as one of their member.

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

By having the total of 168, the 102 and the 30+36=66 will take the 1st and 2nd prime on [The Primes Platform](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#file-lexer-md). This leads to **168 - 29 - 96 = 139 - 96 = 43 primes** on the last of 7th row. That what and why **18+13+12=43** by **[the last 9 cells](https://www.eq19.com/intro/#4th-step-q7113-90)** is standing for!

```
  -----------------+----+----+----+----+----+----+----+----+----+-----
  The last 9 cells |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | Sum 
  =================+====+====+====+====+====+====+====+====+====+=====
  3,2→18+13+12→43  | 73 | 79 | 83 | 89 | 97 | 101| 103| 107| 109|29th →13th→ 2,3
  -----------------+----+----+----+----+----+----+----+----+----+-----

- This 43 is 18+13+12 in bilateral on perfect square of 9 goes to 89 → π(89²) = 1000
```

## Assigning Repositories

Within [a cycle](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#true-prime-pairs) this scheme would generate the [prime platform](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#primes-platform) which is performing ***the rank of 10 shapes*** starting with the primes 2,3,5,7. Via the [11 partitions](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-%CE%B419-vs-18-scenario) as the lexer and [13 frames](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-power-of-168-vs-618) as the parser we do a [recombination](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#scheme-139) to build the [grammar](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-prime-recycling-%CE%B6s) in 6 periods.

```note
We color-code the six hexagons, identifying patterns in key number sequences, including the Fibonacci sequence, powers of two and three, and power of pi. For the series of consecutive powers of pi, we have found that no two fall within the same six-cell hexagon. We have computed this for pi^32, which has less than a 1/400 chance of occurring randomly _([prime-hexagon](https://github.com/kaustubhcs/prime-hexagon#prime-hexagon))_.
```

[![6 minor hexagons](https://user-images.githubusercontent.com/8466209/226644534-00cf4fe3-04f9-4b28-8a8b-674bcf4bd585.png)](https://www.hexspin.com/minor-hexagons/)

When recombination is occur then the prime **13 is forced to → 12** where the impact (Δ1) goes to 18+13+12=43 on the last 7th row. This sequence is [simulated](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-implementation) by a flowchart having 12 arrows flowing on 10 (ten) shapes of prime 31 up to 71 (**40 nodes**).

>Mapping the quantum way within a huge of primes objects (5 to 19) by lexering (11) the ungrammared feed (7) and parsering (13) across syntax (17) _([₠Quantum](https://github.com/eq19))_.

[![flowchart](https://user-images.githubusercontent.com/36441664/128732737-81762604-0ae0-4a90-b5a8-30921cf46efb.png)](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e#assigning-repositories)

I wondered if that property might hold for the incremental powers of phi as well. For this reason I chose to see numbers in the hexagon as quantum, and truncate off the decimal values to determine which integer cell they land in.

>That is what I found.  Phi and its members have a pisano period if the resulting fractional numbers are truncated.

[![Truncate to Determine Integer Values](https://user-images.githubusercontent.com/8466209/229198281-8dbd72fb-cd0b-46c3-8a2c-ddc66107333e.png)](https://www.hexspin.com/phi-not-pi-and-why-i-truncate-to-determine-integer-values/)

By _[The Δ(19 vs 18) Scenario](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef)_ those three are exactly landed in the ***0's cell*** out of Δ18. See that the sum of 30 and 36 is 66 while the difference between 36 and 102 is also 66. 

[![19vs18](https://user-images.githubusercontent.com/8466209/211178117-9a879fd0-163b-442b-87bf-49d76c0b6c50.png)](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef#file-18_feed-md)

By parsering [π(1000)=168 primes](https://www.eq19.com/sitemap.xml) of the 1000 id's across **π(π(10000))-1=200** of this syntax then the (Δ1) would be _[initiated](https://eq19.github.io/init.js)_. 

[![Lexers, Parsers and Interpreters with Chevrotain](https://user-images.githubusercontent.com/8466209/241206698-b4128e07-81ea-4eab-a14a-5d881836b924.png)](https://dev.to/codingwithadam/introduction-to-lexers-parsers-and-interpreters-with-chevrotain-5c7b)

Each result goes to the 9th object of **prime 67** which is 19th prime. So when the cycle has passed the 10th object then the 43 objects will be laid by 9 collumns and slightly forming a _[recombination](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#scheme-139)_ which facilitate them to finaly generate **1000 primes**
