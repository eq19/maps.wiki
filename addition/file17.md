---
💎: 17
🔨: implementation
📂: intro
---
# The Implementation

```note
Eigenvalue curves (right) showing a triple eigenvalue at zero for τ = 1 and double eigenvalues at 1 ± √2i for τ = √43. On the left the graph of 1/|Q(λ)| with the same eigenvalue curves plotted in the ground plane. Green stars indicate the eigenvalues of A, blue stars the roots of puv(λ) and triangles the zeroes of Q0
(λ)
```

[![](https://user-images.githubusercontent.com/8466209/280295887-f552987c-15ff-4cbb-a72c-36cd0a7f4d46.png)](https://github.com/eq19/eq19.github.io/files/13251083/2007.01188.pdf)

Note also that the rate of convergence to infinity in this exampleshould be as the fourth root of t, which is confirmed by the graph (the fourth root of 125000 is about 19).

```note
Four eigenvalues going to infinity. The plot shows the eigenvalues of A + tuu>J for 0 ≤ t ≤ 125000 in red, and the eigenvalues of A − tuu>J for the same range of t in cyan
```

![Four eigenvalues going to infinity](https://user-images.githubusercontent.com/8466209/280523205-4824b461-e3bf-403f-9a36-96919d0ed6e6.png)

```
$True Prime Pairs:
(5,7), (11,13), (17,19)
 
layer | node | sub |  i  |  f.                                       MEC 30 / 2
------+------+-----+-----+------      ‹------------------------------ 0 {-1/2}
      |      |     |  1  | --------------------------
      |      |  1  +-----+                           |    
      |  1   |     |  2  | (5)                       |
      |      |-----+-----+                           |
      |      |     |  3  |                           |
  1   +------+  2  +-----+----                       |
      |      |     |  4  |                           |
      |      +-----+-----+                           |
      |  2   |     |  5  | (7)                       |
      |      |  3  +-----+                           |
      |      |     |  6  |                          11s ‹------- (71)
------+------+-----+-----+------      } (36)         |
      |      |     |  7  |                           |
      |      |  4  +-----+                           |
      |  3   |     |  8  | (11)                      |
      |      +-----+-----+                           |
      |      |     |  9  |                           |
  2   +------|  5  +-----+-----                      |
      |      |     |  10 |                           |
      |      |-----+-----+                           |
      |  4   |     |  11 | (13) ---------------------
      |      |  6  +-----+            ‹------------------------------ 15 {0}
      |      |     |  12 |---------------------------
------+------+-----+-----+------------               |
      |      |     |  13 |                           |
      |      |  7  +-----+                           |
      |  5   |     |  14 | (17)                      |
      |      |-----+-----+                           |
      |      |     |  15 |                           7s ‹------- (43)
  3   +------+  8  +-----+-----       } (36)         |
      |      |     |  16 |                           |
      |      |-----+-----+                           |
      |  6   |     |  17 | (19)                      |
      |      |  9  +-----+                           |
      |      |     |  18 | --------------------------
------|------|-----+-----+------      ‹------------------------------- 30 {+1/2}
```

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

The project is being developed under _[GitHub](https://jekyllrb.com/docs/continuous-integration/github-actions/)_ dan _[Google](https://raw.githubusercontent.com/chetabahana/chetabahana.github.io/master/images/google/gcp_cheat_sheet.png)_ Platfrorms. It is going to setup **[CI/CD](https://en.wikipedia.org/wiki/CI/CD)** for up to _[1000 public repositories](https://gist.github.com/eq19/b32915925d9d365e2e9351f0c4ed786e)_ out of millions that available on GitHub. Each will then be properly [assigned](https://stackoverflow.com/a/43728938/4058484) to [generate](https://jekyllrb.com/docs/plugins/generators/) the cycle of [DNA Recombination](https://gist.github.com/eq19/d2336e28e79702acf38edd182003d5e0#scheme-139).

You may visit our _[mapping scheme](https://gist.github.com/eq19/c9bdc2bbe55f2d162535023c8d321831)_ for more detail.
