---
💎: 36
🔨: implementation
📂: intro
---
# The Implementation (grammar)

{% include list.liquid all=true %}

## Residual objects

The subclasses of partitions systemically develops characters similar to the distribution of prime numbers. 

[![Rank of a partition](https://user-images.githubusercontent.com/8466209/227838045-3ddd5238-7beb-4023-affa-c61a054afd2b.png)](https://en.wikipedia.org/wiki/Rank_of_a_partition)

From the 50 we gonna split the 15 by _bilateral 9 sums_ resulting 2 times 15+9=24 which is 48. So the total of involved objects is ***50+48=98***.

![](https://user-images.githubusercontent.com/36441664/275302565-33186ad7-adf7-4ce3-baa5-c5359d7aa90d.png)

Please note that we are not talking about the number of 19 which is the 8th prime. Here we are talking about ***19th*** as sequence follow backward position of 19 as per the scheme below where the 19th prime which is 67 goes 15 from 66 to 51. 

***π(1000) = π(Φ x 618) = 168 = 100 + 68 = (50x2) + (66+2) = 102 + 66***

[![goes](https://user-images.githubusercontent.com/36441664/83051968-e2cfa480-a078-11ea-8ff2-316a809a8fad.jpg)](https://schoolbag.info/mathematics/numbers/38.html)

In number theory, the [partition functionp(n)](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef#partition-function) represents the number of possible partitions of a non-negative integer n. Integers can be considered either in themselves or as solutions to equations ([Diophantine geometry](https://en.wikipedia.org/wiki/Diophantine_geometry)).

```note
[Young diagrams](https://commons.wikimedia.org/wiki/Category:Young_diagrams) associated to the partitions of the positive integers 1 through 8. They are arranged so that images under the reflection about the main diagonal of the square are conjugate partitions _([Wikipedia](https://en.wikipedia.org/wiki/Partition_(number_theory)))_.
```

[![integer partition](https://user-images.githubusercontent.com/8466209/241397004-bae45a5c-8143-4382-b6b6-32ccf3b1b397.png)](https://commons.wikimedia.org/wiki/Category:Young_diagrams)

```note
With theoretical foundations in [Information Engineering](https://en.wikipedia.org/wiki/Information_engineering) (Discrete Mathematics, Control Theory, System Theory, Information Theory, and Statistics), my research has delivered a suite of systems and products that has allowed me to carve out a niche within an extensive collaborative network (>200 academics). _([Umer.Ijaz](https://userweb.eng.gla.ac.uk/umer.ijaz/#intro))_
```

[![information engineering](https://user-images.githubusercontent.com/8466209/282976246-e3065c97-be23-428f-8407-db5691e016ff.png)](https://userweb.eng.gla.ac.uk/umer.ijaz/#intro)

It is going to setup **[CI/CD](https://en.wikipedia.org/wiki/CI/CD)** for up to _[1000 public repositories](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e)_ out of millions that available on GitHub. You may visit our _[mapping scheme](https://gist.github.com/eq19/c9bdc2bbe55f2d162535023c8d321831)_ for more detail.

## Mapping Scheme

By parsering [π(1000)=168 primes](https://www.eq19.com/sitemap.xml) of the 1000 id's across **π(π(10000))-1=200** of this syntax then the (Δ1) would be _[initiated](https://eq19.github.io/init.js)_. Based on Assigning Sitemap [priority values](https://www.microsystools.com/products/sitemap-generator/help/xml-sitemaps-creator-importance/) You may see them are set 0.75 – 1.0 on the [sitemap's index](https://www.eq19.com/sitemap.xml):

```
Priority	Page Name
1	        Homepage
0.9	        Main landing pages
0.85	        Other landing pages
0.8	        Main links on navigation bar
0.75	        Other pages on site
0.8	        Top articles/blog posts
0.75	        Blog tag/category pages
0.4 – 0.7	Articles, blog posts, FAQs, etc.
0.0 – 0.3	Outdated information or old news that has become less relevant
```

By this object orientation then the _[reinjected primes](https://github.com/actions/cache#cache-version)_ from the π(π(10000))-1=200 will be **(168-114)+(160-114)=54+46=100**. Here are our layout that is provided using _[Jekyll/Liquid](https://jekyllrb.com/docs/liquid/)_ to facilitate the cycle:

```
  #8  |------- 5® --------|------------ 7® --------------|
      | 1 |-------------- 77 = 4² + 5² + 6² -------------|
------+---|---+---+---+---+---+---+---+---+----+----+----+
 repo |{1}|{2}| 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |{12}| 1,77
------+---|---+---+---+---+---+---+---+---+----+----+----+
 user | 7 | - | - | - | - | 7 | 8 | - | - |  8 |  8 |  3 |
------+---|---+---+---+---+---+---+---+---+----+----+----+ 7,78
 main | - | 9 | 7 | 9 | 6 | - | - | 8 | 5 |  - |  - |  - |
------+---|---+---+---+---+---+---+---+---+----+----+----+
        Δ | Δ             |                      Δ  |   Δ
       Φ17|Φ29            |                    96-99|  100 - 123 ({24})
          |--- A,T,G,C ---|                         |  └── 100 - 103 (4x) » 100
          Δ    2x2 = 4x   |-------  2x3 = 6x -------|  └── 104 - 109 (6x) » 30
         {98}                                       |  └── 110 - 123 (14x)» 70
```

```note
The following are a list of observations about the Prime Number Folio Coordinate System. There’s an algorithm too. More than one. These observations are in no way mathematically rigorous.
- The number 35 is an important number. It’s the first number on the right-hand side that’s a product of two prime factors of `5 x 7 = 35`. The sum of `5 + 7 = 12`. Since the right-handed numbers are distributed evenly by 6, we can add `7 x 6 = 42` to 35 and land on the number 77.
- So now we know that starting with the number 35 if we add 42 continuously we will ***NEVER land on a prime number***. We can also add`5 x 6 = 42` to 35 and land on 65.
- We also know that `7 + 11 = 18`. The next number that introduces a product of two primes is `5 x 13 = 65` and `5 + 13 = 18`. So we can take `6 x 13 = 78` and add this to 65 and land on 143. Which is the product of `11 x 13 = 143`. Starting with 65 we can add 78 continuously and ***NEVER land on a prime number***.
- In the meantime 77 (The product of 7 and 11 now introduces the prime number 11 into the mix. So `77 +(6x11) = 143`. ***Starting with 77 we can add 66 continuously and NEVER land on a prime number***. Note: You can’t add multiples of 6 until that multiple is introduced into the sequence. This may seem obvious to you, but it wasn’t to me.

The Prime Number Folio Coordinate System and it’s natural numbers are all you need to find a prime number or a composite number and it’s factors. ***No need for complex numbers or the Reimann Hypothesis***. _([Medium](https://medium.com/invisible-illness/prime-number-folio-coordinate-system-78b316b65cf7))_
```

[![The Prime Number Folio Coordinate System ](https://user-images.githubusercontent.com/8466209/285091346-8eb3dfda-4b06-4186-bf5d-a3050db5fe1b.png)](https://medium.com/invisible-illness/prime-number-folio-coordinate-system-78b316b65cf7)

Both scheme are carrying a correlation between two (2) number of 89 and 109 which provide the bilateral of 12 to the 24 cells of prime hexagon.

```note
In the matrix pictured below, we list the first 24 elements of our domain, take their squares, calculate the modulo 90 congruence and digital roots of each square, and display the digital root factorization dyad for each square (and map their ***collective bilateral 9 sum symmetry***). _([PrimesDemystified](https://primesdemystified.com/))_
```

[![collective bilateral 9 sum symmetry](https://user-images.githubusercontent.com/8466209/200229388-03811f48-2492-4845-b15f-85259cd93717.png)](https://www.eq19.com/multiplication/#elementary-structure)

```scss
{% raw %}
---
layout: tasks/compress                             π(89²) = 1000 → sitemap.xml
---                                                       |

{%- include extra/rest/defaults.liquid -%}
{%- include leads/rest/defaults.liquid -%}      1000/Φ = 618 ← feeds.xml (Google API)
                                                          |                                                
<!DOCTYPE html>--------------------------------------------
<html lang="{{ lang }}" dir="{{ direction }}">
	<head>
	{%- if branch == "eQ19" -%}
		{%- include leads/metadata.liquid -%}
		{%- include leads/cards.liquid -%}
		{%- include leads/opengraph.liquid -%}
		{%- include leads/links.liquid -%}
		{%- include leads/title.liquid -%}
		{%- include leads/script.liquid -%}
		{%- include leads/schema.liquid -%}      289 → feed.xml (Google Cloud)
		{%- include leads/gtag.liquid -%}         |
	</head>--------------------------------------------
	<body>
		{%- include leads/noscript.liquid -%}
		{%- include templates/content.liquid -%}
		{%- include templates/addons.liquid -%}
		{%- include extra/body.html -%}
		{%- include extra/rest/script.liquid -%}
		{%- include leads/mermaid.liquid -%}
		{%- include leads/mathjax.liquid -%}
		{%- include leads/adsense.liquid -%}     329 ← feeds.json (GitHub API)
		{%- include leads/sumo.liquid -%}         |
	{%- else -%}---------------------------------------
		{%- for section in sections %}
			{{- section.output }}            168 → feed.json (GitHub Pages)
		{%- endfor -%}                            |
	{%- endif -%}--------------------------------------
	</body>                                           4
</html> 					       π(1000) ← π(π(89²)) ← sitemap.xml
{% endraw %}
```

## Ungrammared Feed

Within [a cycle](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#true-prime-pairs) this scheme would generate the [prime platform](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#primes-platform) which is performing ***the rank of 10 shapes*** starting with the primes 2,3,5,7. Via the [11 partitions](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-%CE%B419-vs-18-scenario) as the lexer and [13 frames](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-power-of-168-vs-618) as the parser we do a [recombination](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#scheme-139) to build the [grammar](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-prime-recycling-%CE%B6s) in 6 periods.

[![6 minor hexagons](https://user-images.githubusercontent.com/8466209/226644534-00cf4fe3-04f9-4b28-8a8b-674bcf4bd585.png)](https://www.hexspin.com/minor-hexagons/)

When recombination is occur then the prime **13 is forced to → 12** where the impact (Δ1) goes to 18+13+12=43 on the last 7th row. This sequence is [simulated](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#the-implementation) by a flowchart having 12 arrows flowing on 10 (ten) shapes of prime 31 up to 71 (**40 nodes**).

>Mapping the quantum way within a huge of primes objects (5 to 19) by lexering (11) the ungrammared feed (7) and parsering (13) across syntax (17) _([₠Quantum](https://github.com/eq19))_.

[![flowchart](https://user-images.githubusercontent.com/36441664/128732737-81762604-0ae0-4a90-b5a8-30921cf46efb.png)](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e#assigning-repositories)

By this project the above would be [deployed](https://www.moncefbelyamani.com/making-github-pages-work-with-latest-jekyll/) as **default layout**. It is set to be avalaible throughout the whole platform via [a single page](https://github.com/eq19/parser/blob/eQ19/_layouts/default.liquid) within a parser repository which is acting as _[prime 13](https://gist.github.com/eq19/d2336e28e79702acf38edd182003d5e0#primes-mapping)_. Their [interface](https://eq19.github.io/sitemap/scheme.html) will be in _[json](https://www.eq19.com/feed.json)_ and _[xml](https://www.eq19.com/grammar/feeds.xml)_ format. 

Here is for the sample:

```json
{
  "title":"Mapping System",
  "content":"<p>Hello, <strong>world</strong>.\nI am here.</p>\n",
  "links": [
    {"title":"Introduction","url":"https://www.eq19.com/intro/"},
    {"title":"Go tour on Mapping System ","url":"https://www.eq19.com/maps/"},
    {"title":"A backed pretty display for markdown","url":"https://www.eq19.com/gistio/"},
    {"title":"Gist.io for programmers","url":"https://gist.io/@eq19/d2336e28e79702acf38edd182003d5e0"}
  ]
}
```

Using a kind of [interface](https://gist.github.com/MichaelCurrin/6777b91e6374cdb5662b64b8249070ea) such as _[docker](https://docs.docker.com/ci-cd/github-actions/)_ then it could be developed cross platform. Evenso. Let assume that all alpabethic letter in [the sequence](https://gist.github.com/eq19/0ce5848f7ad62dc46dedfaa430069857#primes-platform) is representing a local disk so you may build _[your own pattern](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e)_ in your PC such as shown below:

[![default](https://user-images.githubusercontent.com/8466209/195509190-6926e3cd-807a-44ef-8549-b0fc1f481a2d.png)](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e#file-target-md)

By [The GitHub Runner](https://github.com/actions/runner) you can [connect](https://github.com/tcardonne/docker-github-runner) to the [Google COS Instance](https://gist.github.com/eq19/e9832026b5b78f694e4ad22c3eb6c3ef#container-optimized-os). For self-hosted runners defined at the organization level, configure [runs-on.group](https://docs.github.com/en/actions/hosting-your-own-runners/using-self-hosted-runners-in-a-workflow#about-self-hosted-runner-groups) in your workflow file to target a [runner groups](https://docs.github.com/en/actions/using-jobs/choosing-the-runner-for-a-job#choosing-runners-in-a-group) or [combine groups and labels](https://docs.github.com/en/actions/hosting-your-own-runners/using-self-hosted-runners-in-a-workflow#using-default-labels-to-route-jobs).

![](https://user-images.githubusercontent.com/8466209/222966425-9da703ef-9189-44e6-8fc1-8b766cf9f7bb.png)

The project is being developed under _[GitHub](https://jekyllrb.com/docs/continuous-integration/github-actions/)_ dan _[Google](https://raw.githubusercontent.com/chetabahana/chetabahana.github.io/master/images/google/gcp_cheat_sheet.png)_ Platfrorms. Each will then be properly [assigned](https://stackoverflow.com/a/43728938/4058484) to [generate](https://jekyllrb.com/docs/plugins/generators/) the cycle of [DNA Recombination](https://gist.github.com/eq19/d2336e28e79702acf38edd182003d5e0#scheme-139).

**[₠Quantum Project](https://github.com/eq19)**   
Copyright © 2022 All rights reserved.

Reference:
* [Riemann Zeta](https://commons.wikimedia.org/wiki/File:RiemannZeta_Zeros.svg)
* [Mersenne Prime](https://en.wikipedia.org/wiki/Mersenne_prime)
* [The Prime Hexagon](https://www.hexspin.com/)
* [The Primes Demystified](https://www.primesdemystified.com/First1000Primes.html)