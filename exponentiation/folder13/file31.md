---
💎: 31
🔨: prime
📂: intro
---
# Primes Platform (maps)

{% include list.liquid all=true %}

[Prime hexagon](https://www.hexspin.com/) is a mathematical structure developed by mathematician T. Gallion that is formed when integers are sequentially added to a field of tessellating equilateral triangles, where the path of the integers is changed whenever a prime is encountered.

> This is not easy as they are linked to the nature of prime numbers, and nothing is easy about the nature of prime numbers.  But I begin with this assumption: if the hexagons participate in the Universe in any way other than haphazardly, they must be demonstrably ***congruent to something organized*** _([T. Gallion](https://www.hexspin.com/minor-hexagons/))_.

![](https://user-images.githubusercontent.com/8466209/226643815-f8c926cd-ae36-43d3-b271-8df07272f429.png)

This behaviour in a fundamental causal relation to the primes when the products are entered into the  _[partitions](https://en.wikipedia.org/wiki/Partition_(number_theory))_ system. The subclasses of partitions systemically develops characters similar to the distribution of prime numbers. 

[![Rank of a partition](https://user-images.githubusercontent.com/8466209/227838045-3ddd5238-7beb-4023-affa-c61a054afd2b.png)](https://en.wikipedia.org/wiki/Rank_of_a_partition)

In number theory, the [partition functionp(n)](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef#partition-function) represents the number of possible partitions of a non-negative integer n. Integers can be considered either in themselves or as solutions to equations ([Diophantine geometry](https://en.wikipedia.org/wiki/Diophantine_geometry)).

>[Young diagrams](https://commons.wikimedia.org/wiki/Category:Young_diagrams) associated to the partitions of the positive integers 1 through 8. They are arranged so that images under the reflection about the main diagonal of the square are conjugate partitions _([Wikipedia](https://en.wikipedia.org/wiki/Partition_(number_theory)))_.

[![integer partition](https://user-images.githubusercontent.com/8466209/241397004-bae45a5c-8143-4382-b6b6-32ccf3b1b397.png)](https://commons.wikimedia.org/wiki/Category:Young_diagrams)

By [True Prime Pars](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#true-prime-pairs) we shall take **36 nodes** to conjugate partitions. So the most possible way is taking the 3rd layer which hold the sum 36 of prime pair 19 and 17. Here we start by taking the 2 of **first primes 2 and 3** to 4 as 2x2 and 8 as 2x2x2.

> ..and look at their spins in the hexagon, the resulting colors associated with each number should appear random – unless the sequence I’m investigating is linked to the nature of the prime numbers. That is, if the powers of 10 all returned with blue spin, or as a series of rainbows, or evenly alternating colors or other non-random results, then I’d say ***prime numbers appear to have a linkage to 10***.  I may not know what the the linkage is, just that it appears to exist _([T. Gallion](https://www.hexspin.com/minor-hexagons/))_.

```liquid
  Tabulate Prime by Power of 10
  loop(10) = π(10)-π(1) = 4-0 = 4
  loop(100) = π(100)-π(10)-1th = 25-4-2 = 19
  loop(1000) = π(1000) - π(100) - 10th = 168-25-29 = 114

  -----------------------+----+----+----+----+----+----+----+----+----+-----
   True Prime Pairs Δ    |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | Sum 
  =======================+====+====+====+====+====+====+====+====+====+=====
   19 → π(10)            |  2 |  3 |  5 |  7 |  - |  - |  - |  - |  - | 4th  4 x Root
  -----------------------+----+----+----+----+----+----+----+----+----+-----
   17 → π(20)            | 11 | 13 | 17 | 19 |  - |  - |  - |  - |  - | 8th  4 x Twin
  -----------------------+----+----+----+----+----+----+----+----+----+-----
   13 → π(30) → 12 (Δ1)  | 23 | 29 |  - |  - |  - |  - |  - |  - |  - |10th
  =======================+====+====+====+====+====+====+====+====+====+===== 1st Twin
   11 → π(42)            | 31 | 37 | 41 |  - |  - |  - |  - |  - |  - |13th
  -----------------------+----+----+----+----+----+----+----+----+----+----- 2nd Twin
    7 → π(60) → 19 (Δ12) | 43 | 47 | 53 | 59 |  - |  - |  - |  - |  - |17th
  -----------------------+----+----+----+----+----+----+----+----+----+----- 3rd Twin
    5 → π(72) → 18 (Δ13) | 61 | 67 | 71 |  - |  - |  - |  - |  - |  - |20th
  =======================+====+====+====+====+====+====+====+====+====+===== 4th Twin
    3,2 → 18+13+12 → 43  | 73 | 79 | 83 | 89 | 97 | 101| 103| 107| 109|29th 
  =======================+====+====+====+====+====+====+====+====+====+=====
           Δ                                                            Δ
  12+13+(18+18)+13+12   ← 36th-Δ1=151-1=150=100+2x(13+12)   ←   30th = 113 = 114-1

Sequence:
 By the next layer the 89² will become 89 and 5 become 5² or 25.
 This 89 and 25 are in the same layer with total of 114 or prime 619
 So sequence from the first prime is 1,4,7,10,29,68,89,114,139,168,329,618.
```

The mapping of this sequence will use _[OOP](https://en.wikipedia.org/wiki/Object-oriented_programming)_ between **[168=π(1000)](https://primes.utm.edu/curios/page.php/168.html)** as lexer and **[618=1000/Φ](https://en.wikipedia.org/wiki/Golden_ratio)** as parser while the 109 objects will be assigned as [the runner](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e#file-runner-md) to automate the workflow. 

[![oop](https://user-images.githubusercontent.com/36441664/69957702-c0c7f000-1535-11ea-9472-12725801ae67.png)](https://github.com/chetabahana/chetabahana.github.io/wiki/Skema)

When these subclasses of partitions are flatten out into a matrix, you want to take the Jacobian of each of a stack of targets with respect to a stack of sources, where the Jacobians for each target-source pair are independent .

>It's possible to build a _[Hessian matrix](https://en.wikipedia.org/wiki/Hessian_matrix)_ for a _[Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method_in_optimization)_ step using the Jacobian method. You would first flatten out its axes into a matrix, and flatten out the gradient into a vector _([Tensorflow](https://www.tensorflow.org/guide/advanced_autodiff#batch_jacobian))_. 

[![Batch Jacobian](https://user-images.githubusercontent.com/8466209/229297019-4583e9a7-273d-4489-ab87-37c88be16adb.png)](https://www.tensorflow.org/guide/advanced_autodiff#batch_jacobian)

The code is interspersed with python, shell, perl, also demonstrates how multiple languages can be integrated seamlessly. These include generating variants of their abundance profile, assigning taxonomy and finally generating a rooted [phylogenetic tree](https://en.wikipedia.org/wiki/Phylogenetic_tree).

[![16S rRNA amplicons study](https://user-images.githubusercontent.com/36441664/71659208-5515b480-2d79-11ea-859f-a20dea0cf680.jpg)](https://colab.research.google.com/drive/17Up0gSGF9euhqQ8Ext_2GtSptiPdt4HP)

By taking a distinc function between f(π) as P vs f(i) as NP where e<sup>iπ</sup> + 1 = 0 then theoretically they shall be correlated to get an expression of the prime platform similar to the _Mathematical Elementary Cell 30 ([MEC30](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#true-prime-pairs))_.
