---
layout: default
title: ホーム
permalink: /
eyebrow: Finance × Data Science
hero: '<span>金融市場を、</span><span>データで読み解く。</span>'
hero_lead: 横浜国立大学 五島研究室は、ファイナンスとデータサイエンスを組み合わせた実証研究を行う研究室です。
has_contact: true
---

<nav class="home-directory" aria-labelledby="home-directory-heading">
  <h2 id="home-directory-heading">対象別のご案内</h2>
  <ul>
    <li><a href="{{ '/seminar/' | relative_url }}">学部ゼミ</a> <span>ゼミの活動・選考</span></li>
    <li><a href="{{ '/graduate/' | relative_url }}">大学院（修士・博士）</a> <span>研究指導・入試</span></li>
    <li><a href="{{ '/professional/' | relative_url }}">社会人の方へ</a> <span>仕事と研究の両立</span></li>
    <li><a href="{{ '/industry/' | relative_url }}">企業・団体の方へ</a> <span>共同研究・講演のご相談</span></li>
    <li lang="en"><a href="{{ '/en/graduate/' | relative_url }}">Graduate School in English</a> <span>For international applicants</span></li>
  </ul>
</nav>

<h2 id="research">研究内容</h2>

計量経済学・統計学と、自然言語処理・機械学習などの計算機科学の手法を組み合わせ、金融市場や経済に関する実証研究を行っています。主な研究テーマは次のとおりです。

<dl class="home-research">
  <div>
    <dt>ファイナンス（投資理論）</dt>
    <dd>株式・債券・為替・暗号資産などの金融市場を対象に、資産価格の決まり方やリスクの計測、市場間の連動性、投資家の行動、金融政策が市場に与える影響などを実証的に分析します。</dd>
  </div>
  <div>
    <dt>ESG・気候変動</dt>
    <dd>環境・社会・ガバナンス（ESG）への取り組みや気候変動が、企業の価値やパフォーマンス、金融市場にどのような影響を与えるのかを分析します。サステナブルファイナンスや気候変動リスクの計測などに取り組んでいます。</dd>
  </div>
  <div>
    <dt>テキストデータ分析</dt>
    <dd>ニュース記事や企業の開示資料、SNS などのテキストデータを自然言語処理や機械学習で分析し、市場のセンチメントや景況感を数値化して、株価や企業業績、マクロ経済との関係を明らかにします。</dd>
  </div>
</dl>

<p>研究業績の一覧は <a href="https://researchmap.jp/keiichi-goshima">researchmap</a> をご覧ください。</p>

<h2>学部ゼミで学べること</h2>

<ul>
  <li><a href="{{ '/seminar/#finance' | relative_url }}">ファイナンス</a>。投資のリスクや資産価格を、実際のデータを使って学びます。</li>
  <li><a href="{{ '/seminar/#datascience' | relative_url }}">データサイエンス</a>。統計学や機械学習を学び、Python で分析します。</li>
  <li><a href="{{ '/seminar/#research' | relative_url }}">研究の進め方</a>。論文を読み、問いを立て、データで検証し、学外で発表します。</li>
</ul>

<p><a href="{{ '/finance/' | relative_url }}">ファイナンスとは</a></p>

<h2 id="industry">企業の方へ</h2>

企業・金融機関・官公庁の皆さまから、共同研究・受託研究、学術指導、顧問・社外委員、講演・社内研修などのご相談を承っています。<a href="{{ '/industry/' | relative_url }}">連携メニューとご相談の流れ</a>をご覧ください。

<h2>お知らせ</h2>

<ul class="news-list">
{% for n in site.data.news %}
  <li><span class="news-date">{{ n.date }}</span><span>{% if n.link %}<a href="{{ n.link | relative_url }}">{{ n.text }}</a>{% else %}{{ n.text }}{% endif %}</span></li>
{% endfor %}
</ul>

<h2>研究室の概要</h2>

<div class="table-wrap">
<table class="compare info">
  <tbody>
    <tr><th>名称</th><td>横浜国立大学 五島研究室</td></tr>
    <tr><th>教員</th><td><a href="{{ '/teacher/' | relative_url }}">五島 圭一</a>（大学院国際社会科学研究院 准教授）</td></tr>
    <tr><th>学部</th><td>経営学部（学部ゼミ）</td></tr>
    <tr><th>大学院</th><td>国際社会科学府（修士課程・博士後期課程）、先進実践学環（修士課程）</td></tr>
    <tr><th>研究分野</th><td>ファイナンス、データサイエンス、自然言語処理、機械学習</td></tr>
    <tr><th>学部ゼミ生</th><td>4年生 7名、3年生 3名（2026年）</td></tr>
  </tbody>
</table>
</div>

{% include contact.html text="共同研究・取材・講演のご相談（詳しくは「企業の方へ」をご覧ください）や、ゼミ・大学院進学に関するご質問は、下記のメールアドレスまでご連絡ください。" %}
