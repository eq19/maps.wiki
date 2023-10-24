---
💎: 32
🔨: prime
📂: intro
---
# Δ(19 vs 18) Scenario (feed)

{% include list.liquid all=true %}

## GitHub Profiles

![image](https://github.com/eq19/eq19.github.io/assets/36441664/67e4cc85-97e2-4e67-8b69-793a382e7149)

![image](https://github.com/eq19/eq19.github.io/assets/36441664/37c92ad8-99ee-4137-a7e3-3273d973cf1b)

[![Untitled](https://user-images.githubusercontent.com/8466209/263545034-bdba5ff9-04da-49f2-9fc3-bd9b3f5ae8b3.png)](https://stackoverflow.com/q/7785793/4058484)

Here we can start by taking five (5) repositories to be assigned as the home base and four (4) zones. Let's discuss how to arrange them.

```note
This is where the idea of ***12 fermion fields and 12 boson fields*** come from. These fields are excitations of the underlying theories (the Standard Model) that describe the known Universe in its entirety, and include:
- The six (up, down, strange, charm, bottom, top) quarks, and their antiquark counterparts,
- The three charged (electron, muon, tau) and three neutral (electron neutrino, muon neutrino, tau neutrino) leptons, and their antimatter counterparts,
- The eight gluons (because of the eight possible color combinations),
- The two weak (W-and-Z) bosons,
- The one electromagnetic (photon) boson,
- And the Higgs boson.
```

[![SM-particles](https://github.com/eq19/eq19.github.io/assets/36441664/37b9ddf0-8069-4786-ac49-d918aff20aec)](https://www.forbes.com/sites/startswithabang/2018/11/17/ask-ethan-are-quantum-fields-real/?sh=32c398b3777a)

![particles](https://github.com/eq19/eq19.github.io/assets/36441664/ce06e59d-8168-4352-b531-a5632a5c75ee)

### User Profile

The following sample information is exposed to Jekyll templates in the [site.github](https://github.com/jekyll/github-metadata/blob/main/docs/site.github.md#using-sitegithub) namespace:

```liquid
{% raw %}
{% for item in site.github %}
  * {{ item | jsonify }}: {{ site.github[item] | jsonify }}
{% endfor %}
{% endraw %}
```

Jekyll supports [loading data](https://jekyllrb.com/docs/datafiles/) from YAML, JSON, CSV, and TSV files located in the `_data` directory. Note that CSV and TSV files must contain a header row.


```
{
    "versions": {
        "jekyll": <version>,
        "kramdown": <version>,
        "liquid": <version>,
        "maruku": <version>,
        "rdiscount": <version>,
        "redcarpet": <version>,
        "RedCloth": <version>,
        "jemoji": <version>,
        "jekyll-mentions": <version>,
        "jekyll-redirect-from": <version>,
        "jekyll-sitemap": <version>,
        "github-pages": <version>,
        "ruby": <version>"
    },
    "hostname": "github.com",
    "pages_hostname": "github.io",
    "api_url": "https://api.github.com",
    "help_url": "https://help.github.com",
    "environment": "dotcom",
    "pages_env": "dotcom",
    "public_repositories": [ Repository Objects ],
    "organization_members": [ User Objects ],
    "build_revision": "cbd866ebf142088896cbe71422b949de7f864bce",
    "project_title": "metadata-example",
    "project_tagline": "A GitHub Pages site to showcase repository metadata",
    "owner_name": "github",
    "owner_url": "https://github.com/github",
    "owner_gravatar_url": "https://github.com/github.png",
    "repository_url": "https://github.com/github/metadata-example",
    "repository_nwo": "github/metadata-example",
    "repository_name": "metadata-example",
    "zip_url": "https://github.com/github/metadata-example/zipball/gh-pages",
    "tar_url": "https://github.com/github/metadata-example/tarball/gh-pages",
    "clone_url": "https://github.com/github/metadata-example.git",
    "releases_url": "https://github.com/github/metadata-example/releases",
    "issues_url": "https://github.com/github/metadata-example/issues",
    "wiki_url": "https://github.com/github/metadata-example/wiki",
    "language": null,
    "is_user_page": false,
    "is_project_page": true,
    "show_downloads": true,
    "url": "http://username.github.io/metadata-example", // (or the CNAME)
    "baseurl": "/metadata-example",
    "contributors": [ User Objects ],
    "releases": [ Release Objects ],
    "latest_release": [ Release Object ],
    "private": false,
    "archived": false,
    "disabled": false,
    "license": {
      "key": "mit",
      "name": "MIT License",
      "spdx_id": "MIT",
      "url": "https://api.github.com/licenses/mit"
    },
    "source": {
      "branch": "gh-pages",
      "path": "/"
    }
}
```

The `_data` folder is where you can store additional data for Jekyll to use when generating your site and they will be accessible via `site.data`.

### Organization Profile

We are going to correlate the user profiles with the organizations. Therefore we will need to add additional data. For [adding new entry](https://stackoverflow.com/a/57537190/4058484) we can use ***[jq](https://stedolan.github.io/jq/)***.

```bash
$ echo '[ "data1" ]' | jq '. + [ "data2" ]'
[
  "data1",
  "data2"
]

$ echo '{"key1": "value1"}' | jq '. + {"key2": "value2"}'
{
  "key1": "value1",
  "key2": "value2"
}

$ echo '[ {"key1": "value1"} ]' | jq '. + [{"key2": "value2"}]'
[
  {
    "key1": "value1"
  },
  {
    "key2": "value2"
  }
]
```

All of the repositories are arranged by hexagonal forms of `modulo 6`. So each of them will consist of one (1) sub root frame, one (1) sub home page and four (4) sub zones.

```bash
gh api -H "${HEADER}" /user/orgs  --jq '.[].login' | sort -uf | yq eval -P | sed "s/ /, /g" > /tmp/user_orgs
IFS=', '; array=($(cat /tmp/user_orgs))

echo "[" > _data/orgs.json
for ((i=0; i < ${#array[@]}; i++)); do
  
  gh api -H "${HEADER}" /orgs/${array[$i]} >> _data/orgs.json
  IFS=', '; p1=($(pinned_repos.rb ${array[$i]} member | yq eval -P | sed "s/ /, /g"))      
  IFS=', '; p2=($(pinned_repos.rb ${array[$i]} public | yq eval -P | sed "s/ /, /g"))      
      
  gh api -H "${HEADER}" /orgs/${array[$i]} | jq '. +
    {"key1": ["'${p1[0]}'","'${p1[1]}'","'${p1[2]}'","'${p1[3]}'","'${p1[4]}'","'${p1[5]}'"]} +       
    {"key2": ["'${p2[0]}'","'${p2[1]}'","'${p2[2]}'","'${p2[3]}'","'${p2[4]}'","'${p2[5]}'"]}' >> /tmp/orgs.json

  if [[ "$i" -lt "${#array[@]}-1" ]]; then echo "," >> _data/orgs.json; fi
done
echo "]" >> _data/orgs.json
```

By each of organizations we can create a profile inside a [`.github`](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#adding-a-public-organization-profile-readme) repository. We also use this repository to propagate the root function so it stands as ***Root Profiles***

## Root Profiles

By executing the shell code above then using _Jekyll/liquid_ we can tabulate repositories based on the two (2) user profiles and eleven (11) organizations.

```note
You can share information about how to engage with your organization by creating an ***organization profile README*** for both public users and members of the organization. GitHub shows your organization profile README in the "Overview" tab of your organization. _([GitHub](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile))_
```

```liquid
{% raw %}
{% for item in site.data.orgs %}
  1. {{ item.name | jsonify }}
     - {{ item.key1 | jsonify }}
     - {{ item.key2 | jsonify }}
{% endfor %}
{% endraw %}
```

Below is the result of the code above for the eleven (11) organizations. Combining with their root profiles and two (2) user repositories then the total will be 168.

```tip
Each of the user profiles will have ***seven (7) user repositories*** consist of one (1) main of [`github.io`](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll) and six (6) user pinned repositories. Meanwhile each of organizations will have one (1) profile of [`.github`](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#adding-a-public-organization-profile-readme) repository and ***thirteen (13) organization repositories*** consist of one (1) main of [`github.io`](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site), and twelve (12) pinned repositories under [`member and public view`](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#pinning-repositories-to-your-organizations-profile) of six (6) repositories each.
```

***7 + (11 x 1) + 7 + (11 x 13) = 24 x 7 = 168***

{% for item in site.data.orgs %}
  1. {{ item.name | jsonify }}
     - {{ item.key1 | jsonify }}
     - {{ item.key2 | jsonify }}
{% endfor %}

These 11 set of organizations will be organized per the scheme below. We are going to compile the result which shall confirm to 1000 nodes.

```warning
The root function of ***13 repositories*** per each of organization above is not arranged to directly follow to the hexagonal forms but through _[the 18 gist](https://gist.github.com/eq19)_ via their _[.github profiles](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#adding-a-public-organization-profile-readme)_.
```

[![Mystery of the First 1000 Prime Numbers](https://user-images.githubusercontent.com/8466209/225830554-007fbd06-9d7d-44e8-867d-c7b0188bf488.png)](https://www.primesdemystified.com/First1000Primes.html)

This tabulation is confined within a [24-cell hexagon](https://www.hexspin.com/defining-the-prime-hexagon/) which is formed when integers are sequentially added to a field of [tessellating](https://hexnet.org/content/hexagonal-geometry#tessellation) equilateral triangles.

```note
And the following study illustrates a period-24 palindromic cascade culminating in the Fibonacci digital root sequence (also period-24). _([PrimeDemystified](https://www.primesdemystified.com/First1000Primes.html))_
```

***5 + 2 x 5 x 168 = 5 + 1680 = 1685 = 5 x 337 root functions***

[![spin](https://user-images.githubusercontent.com/8466209/226644534-00cf4fe3-04f9-4b28-8a8b-674bcf4bd585.png)]()

By the [Structure of MEC30](https://www.eq19.com/multiplication/#mec30-structure), each repositories brings their own wiki of 37 files which are organized by a set of seven (7) gists. So by the ***11 organizations*** there will be a total set of `11 x 7 = 77` objects which are organized by the rest of `18 - 7 = 11` gists.

![](https://user-images.githubusercontent.com/36441664/262341222-6c71005e-2f44-45d9-ac42-b1464c045a45.png)

The configuration between these wikis and gists would bring the nodes of the objects in to clustering between ***prime pair 11 and 13*** which will need the implementation of the complex numbers. Such detail will be discussed on the following topics.

```tip
In line to the gist purposes, our project gist will finally provide a simple way to share code snippets which are taken out and set from each of the involved repositories to become ennably executed by _[GitHub Features](https://github.com/features/)_. So all the result of such arrangement ***can only be viewed on a website*** (not by the wiki nor the gist).
```

[![Pinning repositories](https://user-images.githubusercontent.com/36441664/264038737-f7785285-fb1f-4351-9a3b-07a692f43791.png)](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#about-your-organizations-profile-page)

Thus the arrangement of all repositories will be the key point to enable us to [explore the prime hexagon](https://github.com/kaustubhcs/prime-hexagon) quickly and discover patterns that can be further analyzed
