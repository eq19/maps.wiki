---
💎: 2
🚀: 163
🔨: 18
📂: gist
---
# True Prime Pairs

{% include list.liquid all=true %}

This is the partial of _[the mapping scheme](https://gist.github.com/eq19/c9bdc2bbe55f2d162535023c8d321831)_ of our [₠Quantum Project](https://github.com/eq19). Our mapping is _[simulating](https://www.amcrou.ch/configuring-environments-when-building-sites-with-jekyll)_ a recombination of the **three (3) layers** of these [prime pairs](https://en.wikipedia.org/wiki/Twin_prime). 

![default](https://user-images.githubusercontent.com/8466209/199364847-6a8d2d64-ee12-4379-bfa6-9f5d9fa7da59.png)

In short this project is mapping [the quantum way](https://www.eq19.com/) within a huge of **[prime objects (5 to 19)](https://github.com/eq19)** by [lexering](https://www.eq19.com/lexer) (11) the un[grammar](https://www.eq19.com/grammar)ed feed (7) and [parsering](https://www.eq19.com/parser) (13) across [syntax](https://www.eq19.com/syntax) (17). 

```note
The 5+7+11+13 is the smallest square number expressible as the sum of four consecutive primes which are also two couples of prime twins!
- Their sum is 36 which is [the smallest square](https://primes.utm.edu/curios/page.php?number_id=270) that is the sum of a twin prime pair {17, 19}.
- This 36 is the smallest number expressible as the sum of consecutive prime in **two (2) ways** (5+7+11+13 and 17+19). 
```

```liquid
$True Prime Pairs:
 (5,7), (11,13), (17,19)
 
 layer|  i  |   f
 -----+-----+---------
      |  1  | 5
   1  +-----+
      |  2  | 7
 -----+-----+---  } 36 » 6®
      |  3  | 11
   2  +-----+
      |  4  | 13
 -----+-----+---------
      |  5  | 17
   3  +-----+     } 36 » 6®
      |  6  | 19
 -----+-----+---------
```

{% assign test1="virtual/file68.md" %}
{% assign test2="virtual/file50.md" %}

{% include {{ test1 }} all=true %}
{% include {{ test2 }} all=true %}
