---
layout: default
title: ホーム
permalink: /
hero: 金融市場の実証研究
hero_lead: 株価や金利のデータから、資産価格の決まり方と投資のリスクを研究します。
has_contact: true
---

<nav class="home-guide" aria-label="研究室のご案内">
  <ul class="home-guide-list">
    <li>
      <a class="home-guide-link" href="{{ '/seminar/' | relative_url }}">
        学部ゼミ
        {% include icon.html name="arrow" %}
      </a>
    </li>
    <li>
      <a class="home-guide-link" href="{{ '/graduate/' | relative_url }}">
        大学院（修士・博士）
        {% include icon.html name="arrow" %}
      </a>
    </li>
  </ul>
</nav>

<section class="home-section" aria-labelledby="research">
  <h2 id="research">研究テーマ</h2>
  <dl class="home-research">
    <div>
      <dt>資産価格と投資リスク</dt>
      <dd>株式・債券・為替の値動きや、市場間の連動を分析します。</dd>
    </div>
    <div>
      <dt>気候変動と企業価値</dt>
      <dd>気候リスクや企業の環境対策が、企業価値や金融市場にどう反映されるかを調べます。</dd>
    </div>
    <div>
      <dt>ニュース・企業開示と株価</dt>
      <dd>記事や開示資料の内容と、株価や企業業績との関係を調べます。</dd>
    </div>
  </dl>
  <ul class="home-links">
    <li><a href="{{ '/finance/' | relative_url }}">ファイナンスとは</a></li>
    <li><a href="https://researchmap.jp/keiichi-goshima">研究業績（researchmap）</a></li>
  </ul>
</section>

<section class="home-section" aria-labelledby="news">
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
  <p id="presentations"><a href="{{ '/seminar/#results' | relative_url }}">ゼミ生の研究発表一覧</a></p>
  {% endif %}
</section>

<section class="home-section" aria-labelledby="profile">
  <h2 id="profile">教員紹介</h2>
  <p><a href="{{ '/teacher/' | relative_url }}">五島 圭一</a><br>横浜国立大学 大学院国際社会科学研究院 准教授</p>
</section>

{% capture contact_text %}ゼミ・大学院進学のご質問や、共同研究・取材・講演のご相談はメールで受け付けています。 <a id="industry" href="{{ '/industry/' | relative_url }}">企業・団体の方へ</a>{% endcapture %}
{% include contact.html text=contact_text %}
