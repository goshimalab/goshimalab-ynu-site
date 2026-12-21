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

<section class="home-section home-about" aria-labelledby="about">
  <p class="home-eyebrow">About</p>
  <h2 id="about">研究室について</h2>
  <p class="home-about-lead">五島研究室は、横浜国立大学 経営学部・大学院国際社会科学府でファイナンス（金融・投資）の実証研究に取り組んでいます。統計学・計量経済学に加えて、機械学習や自然言語処理も使い、実際の金融データで仮説を確かめます。</p>
  <dl class="home-facts">
    <div>
      <dt>学部ゼミ</dt>
      <dd><strong>10</strong>名</dd>
      <dd class="home-facts-note">4年生7名・3年生3名（2026年）</dd>
    </div>
    <div>
      <dt>大学院</dt>
      <dd><strong>修士・博士</strong></dd>
      <dd class="home-facts-note">社会人・他大学からの進学も歓迎</dd>
    </div>
    <div>
      <dt>教員の受賞</dt>
      <dd><strong>5</strong>件</dd>
      <dd class="home-facts-note">証券アナリストジャーナル賞ほか</dd>
    </div>
  </dl>
</section>

<section class="home-section" aria-labelledby="research">
  <p class="home-eyebrow">Research</p>
  <h2 id="research">研究テーマ</h2>
  <ul class="home-research">
    <li>
      <span class="home-research-icon">{% include icon.html name="chart" %}</span>
      <h3>資産価格と投資リスク</h3>
      <p>株式・債券・為替・暗号資産の値動きや、市場間の連動を分析します。</p>
      <p class="home-research-q">複数の資産を組み合わせると、リスクはどのくらい下がるか？</p>
    </li>
    <li>
      <span class="home-research-icon">{% include icon.html name="leaf" %}</span>
      <h3>気候変動と企業価値</h3>
      <p>気候リスクや企業の環境対策が、企業価値や金融市場にどう反映されるかを調べます。</p>
      <p class="home-research-q">企業のCO2排出量によって、株式の評価は変わるか？</p>
    </li>
    <li>
      <span class="home-research-icon">{% include icon.html name="text" %}</span>
      <h3>ニュース・企業開示と株価</h3>
      <p>記事や開示資料、SNSの内容と、株価や企業業績との関係を調べます。</p>
      <p class="home-research-q">どの情報が株式リターンの予測に役立つか？</p>
    </li>
  </ul>
  <div class="home-methods">
    <p class="home-methods-label">使う手法</p>
    <ul>
      <li>統計学・計量経済学</li>
      <li>機械学習・深層学習</li>
      <li>自然言語処理</li>
      <li>Python によるデータ分析</li>
    </ul>
  </div>
  <ul class="home-links">
    <li><a href="{{ '/finance/' | relative_url }}">ファイナンスとは{% include icon.html name="arrow" %}</a></li>
    <li><a href="https://researchmap.jp/keiichi-goshima">研究業績（researchmap）{% include icon.html name="arrow" %}</a></li>
  </ul>
</section>

<section class="home-section" aria-labelledby="study">
  <p class="home-eyebrow">Study</p>
  <h2 id="study">研究室で学ぶ</h2>
  <div class="home-programs">
    <a class="home-program" href="{{ '/seminar/' | relative_url }}">
      <span class="home-program-label">経営学部</span>
      <h3>学部ゼミ</h3>
      <p>論文を読み、仮説を立て、実際の金融データで確かめます。プログラミングやデータ分析が初めての方も歓迎します。</p>
      <ol class="home-steps">
        <li><span>2年次</span>論文の輪読と演習で基礎を習得</li>
        <li><span>3年次</span>グループでコンペ・学会発表</li>
        <li><span>4年次</span>1年かけて卒業論文</li>
      </ol>
      <span class="home-program-more">学部ゼミの案内{% include icon.html name="arrow" %}</span>
    </a>
    <a class="home-program" href="{{ '/graduate/' | relative_url }}">
      <span class="home-program-label">国際社会科学府・先進実践学環</span>
      <h3>大学院（修士・博士）</h3>
      <p>関心に合わせて研究テーマを設定し、学会発表や査読付学術雑誌への投稿を目指します。出身分野や大学は問いません。</p>
      <ul class="home-steps">
        <li><span>指導</span>週1回を目安にミーティング</li>
        <li><span>環境</span>コアタイムなし・オンライン可</li>
        <li><span>対象</span>修士課程・博士後期課程</li>
      </ul>
      <span class="home-program-more">大学院の案内{% include icon.html name="arrow" %}</span>
    </a>
  </div>
  <ul class="home-links">
    <li><a href="{{ '/professional/' | relative_url }}">社会人の方へ{% include icon.html name="arrow" %}</a></li>
    <li><a href="{{ '/en/graduate/' | relative_url }}" lang="en">English{% include icon.html name="arrow" %}</a></li>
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

<section class="home-section home-profile" aria-labelledby="profile">
  <p class="home-eyebrow">Faculty</p>
  <h2 id="profile">教員紹介</h2>
  <div class="home-profile-body">
    <div>
      <p class="home-profile-name"><a href="{{ '/teacher/' | relative_url }}">五島 圭一</a><small>GOSHIMA Keiichi</small></p>
      <p>横浜国立大学 大学院国際社会科学研究院 准教授<br>博士（工学）・東京工業大学</p>
      <p>日本銀行金融研究所、早稲田大学、三菱UFJ銀行等を経て、2023年より現職。学術研究と実務の両方の視点から、金融データの分析に取り組んでいます。</p>
    </div>
    <dl class="home-profile-facts">
      <div>
        <dt>主な受賞</dt>
        <dd>2024年度企業金融研究奨励賞・優秀賞</dd>
        <dd>証券アナリストジャーナル賞（2015年度・2022年度）</dd>
      </div>
      <div>
        <dt>研究助成</dt>
        <dd>金融市場における気候変動リスク計測に関する研究（科研費 若手研究・2024–2026年）</dd>
      </div>
    </dl>
  </div>
  <ul class="home-links">
    <li><a href="{{ '/teacher/' | relative_url }}">略歴・受賞歴・担当授業{% include icon.html name="arrow" %}</a></li>
  </ul>
</section>

<div class="home-bottom">
  <section class="home-industry" aria-labelledby="industry">
    <h2 id="industry">企業・団体の方へ</h2>
    <p>共同研究・受託研究、学術指導、顧問・社外委員、講演・社内研修などのご相談を承っています。</p>
    <p><a href="{{ '/industry/' | relative_url }}">連携メニューと進め方</a></p>
  </section>

  {% capture contact_text %}ゼミ・大学院進学のご質問や、共同研究・取材・講演のご相談はメールで受け付けています。{% endcapture %}
  {% include contact.html text=contact_text %}
</div>
