---
💎: 27
🔨: recycling
📂: intro
---
# Recycling (spin 9)

>This progression 41,43,47,53,61,71,83,97,113,131 whose general term is ***41+x+xx***, is as much remarkable since the ***40 first terms*** are all prime numbers _([Euler's letter to Bernoulli](https://math.stackexchange.com/a/1722188/908994))_.
 
```liquid
1st layer:
It has a total of 1000 numbers
Total primes = π(1000) = 168 primes

2nd layer:
It will start by π(168)+1 as the 40th prime
It has 100x100 numbers or π(π(10000)) = 201 primes
Total cum primes = 168 + (201-40) = 168+161 = 329 primes

3rd layer:
Behave the same as 2nd layer which has a total of 329 primes
The primes will start by π(π(π(1000th prime)))+1 as the 40th prime
This 1000 primes will become 1000 numbers by 1st layer of the next level
Total of all primes = 329 + (329-40) = 329+289 = 618 = 619-1 = 619 primes - Δ1 
```

Plottng ***40th prime scheme*** of the three (3) layers with all the features of 3rd prime identity as explained above then they would form their recycing through the three (3) times bilateral 9 sums as shown below.

***89^2 - 1 = 7920 = 22 x 360 = 66 x 120 = (168 - 102) x 120***

[![default](https://user-images.githubusercontent.com/8466209/225589915-8f7690c8-4c17-4232-be51-63e79efb2c51.png)](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#true-prime-pairs)

I wondered if that property might hold for the incremental powers of phi as well. For this reason I chose to see numbers in the hexagon as quantum, and truncate off the decimal values to determine which integer cell they land in.

>That is what I found.  Phi and its members have a pisano period if the resulting fractional numbers are truncated.

[![Truncate to Determine Integer Values](https://user-images.githubusercontent.com/8466209/229198281-8dbd72fb-cd0b-46c3-8a2c-ddc66107333e.png)](https://www.hexspin.com/phi-not-pi-and-why-i-truncate-to-determine-integer-values/)

```
$True Prime Pairs:
(5,7), (11,13), (17,19)
 
layer | node | sub |  i  |  j  |  f                                       MEC30 / 2
------+------+-----+-----+-----+------      ‹----------------------------- 0 {-1/2}
      |      |     |  1  |   1  |------------ (71) --------
                      
      |      |  1  +-----+   2                        |    

      |  1   |     |  2  |   3  | (5)                       |
      |      |-----+-----+-----|                          |
      |      |     |  3  |   4                         |

  1   +------+  2  +-----+   5   <--- 23 x MEC30      |

      |      |     |  4  |   6                        |
      |      +-----+-----+-----                           |
      |  2   |     |  5  |   7  (7)                       |

      |      |  3  +-----+   8                         |

      |      |     |  6  |   9                       11 × 30 = 330 √
------+------+-----+-----+------      } (36)         |
      |      |     |  7  |  10                         |

      |      |  4  +-----+  20                        |

      |  3   |     |  8  |  30 (11) <- ∆8 = 109²-89²     |
      |      +-----+-----+                           |
      |      |     |  9  |  40 ‹----- ∆18 = (89-71)      |

  2   +------|  5  +-----+  50 <--- 13 x MEC30      |

      |      |     |  10 |  60 ‹- ∆10 = 330 - 40 = 290 √ |
      |      |-----+-----+                           |
      |  4   |     |  11 |  70 (13) ------- (71) -------- ‹----- 11 x MEC30

      |      |  6  +-----+  80          ‹------------------------------- 15 {0}

      |      |     |  12 |  90 ------------ (43) --------
------+------+-----+-----+------------               |
      |      |     |  13 | 100                         |

      |      |  7  +-----+ 200                         |

      |  5   |     |  14 | 300 (17) <--- 17 x MEC30      |
      |      |-----+-----+                           |
      |      |     |  15 | 400                          7 × 24 = 168 = π(1000)

  3   +------+  8  +-----+ 500       } (36)         |

      |      |     |  16 | 600                         |
      |      |-----+-----+                           |
      |  6   |     |  17 | 700 (19) <--- 19 x MEC30      |                     

      |      |  9  +-----+ 800                         |

      |      |     |  18 | 900 ------------ (43) -------- ‹----- 7 x MEC30
------|------|-----+-----+------      ‹---------------------------- 30 {+1/2}
                                                                    MEC30 / 2
```