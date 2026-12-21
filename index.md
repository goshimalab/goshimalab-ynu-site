---
layout: default
title: ホーム
permalink: /
eyebrow: Goshima Lab · Empirical Finance
hero: 金融市場の実証研究
hero_lead: 株価や金利のデータから、資産価格の決まり方と投資のリスクを研究します。
hero_links:
  - label: 学部ゼミ
    url: /seminar/
  - label: 大学院（修士・博士）
    url: /graduate/
has_contact: true
---

<section class="home-section" aria-labelledby="research">
  <p class="home-eyebrow">Research</p>
  <h2 id="research">研究テーマ</h2>
  <ul class="home-research">
    <li>
      <span class="home-research-icon">{% include icon.html name="chart" %}</span>
      <h3>資産価格と投資リスク</h3>
      <p>株式・債券・為替の値動きや、市場間の連動を分析します。</p>
    </li>
    <li>
      <span class="home-research-icon">{% include icon.html name="leaf" %}</span>
      <h3>気候変動と企業価値</h3>
      <p>気候リスクや企業の環境対策が、企業価値や金融市場にどう反映されるかを調べます。</p>
    </li>
    <li>
      <span class="home-research-icon">{% include icon.html name="text" %}</span>
      <h3>ニュース・企業開示と株価</h3>
      <p>記事や開示資料の内容と、株価や企業業績との関係を調べます。</p>
    </li>
  </ul>
  <ul class="home-links">
    <li><a href="{{ '/finance/' | relative_url }}">ファイナンスとは{% include icon.html name="arrow" %}</a></li>
    <li><a href="https://researchmap.jp/keiichi-goshima">研究業績（researchmap）{% include icon.html name="arrow" %}</a></li>
  </ul>
</section>

<section class="home-section" aria-labelledby="news">
  <p class="home-eyebrow">News</p>
  <h2 id="news">お知らせ</h2>
  <ul class="home-entries">
    {% for n in site.data.news %}
    <li>
      <span class="home-entry-meta">{{ n.date }}</span>
      <span>{% if n.link %}<a href="{{ n.link | relative_url }}">{{ n.text }}</a>{% else %}{{ n.text }}{% endif %}</span>
    </li>
    {% endfor %}
  </ul>
  {% assign latest_publications = site.data.publications | first %}
  {% if latest_publications.items.size > 0 %}
  <ul class="home-links" id="presentations">
    <li><a href="{{ '/seminar/#results' | relative_url }}">ゼミ生の研究発表一覧{% include icon.html name="arrow" %}</a></li>
  </ul>
  {% endif %}
</section>

<div class="home-bottom">
  <section class="home-section home-profile" aria-labelledby="profile">
    <h2 id="profile">教員紹介</h2>
    <p class="home-profile-name"><a href="{{ '/teacher/' | relative_url }}">五島 圭一</a></p>
    <p>横浜国立大学 大学院国際社会科学研究院 准教授</p>
  </section>

  {% capture contact_text %}ゼミ・大学院進学のご質問や、共同研究・取材・講演のご相談はメールで受け付けています。 <a id="industry" href="{{ '/industry/' | relative_url }}">企業・団体の方へ</a>{% endcapture %}
  {% include contact.html text=contact_text %}
</div>
