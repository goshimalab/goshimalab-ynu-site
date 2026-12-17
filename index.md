---
layout: default
title: ホーム
permalink: /
eyebrow: 横浜国立大学 五島研究室
hero: '<span>金融市場を、</span><span>データで読み解く。</span>'
hero_lead: 株価や金利のデータから、資産価格の決まり方と投資のリスクを研究します。
has_contact: true
---

<nav class="home-guide" aria-label="研究室のご案内">
  <ul class="home-guide-list">
    <li>
      <a class="home-guide-link" href="{{ '/seminar/' | relative_url }}">
        <strong>学部ゼミ</strong>
        <span>学ぶテーマ・3年間の活動・選考</span>
        {% include icon.html name="arrow" %}
      </a>
    </li>
    <li>
      <a class="home-guide-link" href="{{ '/graduate/' | relative_url }}">
        <strong>大学院（修士・博士）</strong>
        <span>研究テーマ・研究指導・入試</span>
        {% include icon.html name="arrow" %}
      </a>
    </li>
  </ul>
  <ul class="home-links">
    <li><a href="{{ '/professional/' | relative_url }}">社会人の方へ</a></li>
    <li lang="en"><a href="{{ '/en/graduate/' | relative_url }}">Graduate School in English</a></li>
    <li id="industry"><a href="{{ '/industry/' | relative_url }}">企業・団体の方へ</a></li>
  </ul>
</nav>

<section class="home-section" aria-labelledby="research">
  <h2 id="research">ファイナンスの研究テーマ</h2>
  <dl class="home-research">
    <div>
      <dt>{% include icon.html name="chart" %}資産価格と投資リスク</dt>
      <dd>株式・債券・為替の値動きや、市場間の連動を分析します。</dd>
    </div>
    <div>
      <dt>{% include icon.html name="leaf" %}気候変動と企業価値</dt>
      <dd>気候リスクや企業の環境対策が、企業価値や金融市場にどう反映されるかを調べます。</dd>
    </div>
    <div>
      <dt>{% include icon.html name="text" %}ニュース・企業開示と株価</dt>
      <dd>記事や開示資料の内容と、株価や企業業績との関係を調べます。</dd>
    </div>
  </dl>
  <ul class="home-links">
    <li><a href="{{ '/finance/' | relative_url }}">ファイナンスとは</a></li>
    <li><a href="https://researchmap.jp/keiichi-goshima">研究業績（researchmap）</a></li>
  </ul>
</section>

<div class="home-section home-updates">
  {% assign latest_publications = site.data.publications | first %}
  {% if latest_publications.items.size > 0 %}
  <section aria-labelledby="presentations">
    <h2 id="presentations">学生の研究発表</h2>
    <ul class="home-entries">
      {% for publication in latest_publications.items limit: 2 %}
      <li>
        <strong>{{ publication.title | escape }}</strong>
        <span class="home-entry-meta">{{ publication.venue | escape }}{% if publication.date %}（{{ publication.date | escape }}）{% endif %}</span>
      </li>
      {% endfor %}
    </ul>
    <a class="home-section-link" href="{{ '/seminar/#results' | relative_url }}">ゼミ生の研究発表一覧</a>
  </section>
  {% endif %}

  <section aria-labelledby="news">
    <h2 id="news">お知らせ</h2>
    <ul class="home-entries">
      {% for n in site.data.news %}
      <li>
        <span class="home-entry-meta">{{ n.date }}</span>
        {% if n.link %}<a href="{{ n.link | relative_url }}">{{ n.text }}</a>{% else %}{{ n.text }}{% endif %}
      </li>
      {% endfor %}
    </ul>
  </section>
</div>

<section class="home-section home-profile" aria-labelledby="profile">
  <h2 id="profile">教員紹介</h2>
  <p><a href="{{ '/teacher/' | relative_url }}">五島 圭一</a><span>横浜国立大学 大学院国際社会科学研究院 准教授</span></p>
</section>

{% include contact.html text="ゼミ・大学院進学のご質問や、共同研究・取材・講演のご相談を受け付けています。" %}
