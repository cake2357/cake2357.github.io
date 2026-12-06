---
layout: default
title: cake2357の個人ページ
permalink: /
---

<h1 class="home-title">{{ page.title | escape }}</h1>

<p class="intro">機械学習と数理最適化に関心があります。Pythonで実装しながら、LLMやRAGについても学んでいます。</p>

[CV]({{ '/cv/' | relative_url }})

<section aria-labelledby="home-works">
  <h2 id="home-works">制作物</h2>

{% assign featured_works = site.data.works | where: "featured", true %}
{% include work-list.html works=featured_works %}

  <p><a href="{{ '/works/' | relative_url }}">制作物一覧</a></p>
</section>

[記事一覧]({{ '/blog/' | relative_url }})
