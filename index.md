---
layout: default
title: ホーム
permalink: /
eyebrow: 横浜国立大学 五島研究室
hero: '<span>金融市場を、</span><span>データで読み解く。</span>'
hero_lead: 株価や金利などのデータを使い、資産価格の決まり方や投資のリスクを研究するファイナンスの研究室です。
has_contact: true
---

<nav class="home-guide" aria-label="学部ゼミ・大学院のご案内">
  <ul class="home-guide-list">
    <li>
      <a class="home-guide-link" href="{{ '/seminar/' | relative_url }}">
        <strong>学部ゼミ</strong>
        <span>学ぶテーマ・3年間の活動・選考</span>
      </a>
    </li>
    <li>
      <a class="home-guide-link" href="{{ '/graduate/' | relative_url }}">
        <strong>大学院（修士・博士）</strong>
        <span>研究テーマ・研究指導・入試</span>
      </a>
      <ul class="home-guide-related">
        <li><a href="{{ '/professional/' | relative_url }}">社会人の方へ</a></li>
        <li lang="en"><a href="{{ '/en/graduate/' | relative_url }}">Graduate School in English</a></li>
      </ul>
    </li>
  </ul>
</nav>
<p class="home-company" id="industry"><a href="{{ '/industry/' | relative_url }}">企業・団体の方へ</a> <span>共同研究・講演などのご相談</span></p>

<h2 id="research">ファイナンスの研究テーマ</h2>

<dl class="home-research">
  <div>
    <dt>資産価格はどう決まり、投資にはどんなリスクがあるか？</dt>
    <dd>株式や債券、為替などのデータから、価格の変動や市場間の連動を分析します。</dd>
  </div>
  <div>
    <dt>気候変動は株式の評価にどう影響するか？</dt>
    <dd>気候変動のリスクや企業の環境への取り組みが、企業価値や金融市場にどう反映されるかを調べます。</dd>
  </div>
  <div>
    <dt>ニュースや企業開示は株価にどう関係するか？</dt>
    <dd>ニュース記事や企業の開示資料を分析し、記事や開示の内容と株価や企業業績との関係を調べます。</dd>
  </div>
</dl>

<p><a href="{{ '/finance/' | relative_url }}">ファイナンスとは</a> · <a href="https://researchmap.jp/keiichi-goshima">研究業績（researchmap）</a></p>

{% assign latest_publications = site.data.publications | first %}
{% if latest_publications.items.size > 0 %}
<h2>学生の研究発表</h2>

<ul class="home-presentations">
  {% for publication in latest_publications.items limit: 2 %}
  <li>
    <strong>{{ publication.title | escape }}</strong>
    <span>{{ publication.venue | escape }}{% if publication.date %}（{{ publication.date | escape }}）{% endif %}</span>
  </li>
  {% endfor %}
</ul>

<p><a href="{{ '/seminar/#results' | relative_url }}">ゼミ生の研究発表一覧</a></p>
{% endif %}

<h2>お知らせ</h2>

<ul class="news-list">
{% for n in site.data.news %}
  <li><span class="news-date">{{ n.date }}</span><span>{% if n.link %}<a href="{{ n.link | relative_url }}">{{ n.text }}</a>{% else %}{{ n.text }}{% endif %}</span></li>
{% endfor %}
</ul>

<h2>教員紹介</h2>

<p><a href="{{ '/teacher/' | relative_url }}">五島 圭一</a>（横浜国立大学 大学院国際社会科学研究院 准教授）</p>

{% include contact.html text="共同研究・取材・講演のご相談（詳しくは「企業の方へ」をご覧ください）や、ゼミ・大学院進学に関するご質問は、下記のメールアドレスまでご連絡ください。" %}
