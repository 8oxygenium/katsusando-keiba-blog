---
layout: page
title: カツサンド指数
permalink: /shisu/
---

その日の対象レース（重賞全部＋少頭数1レース）の全頭を、近走・コース実績・騎手・血統適性・人気の5項目で点数化した指数です。機械学習ではなく、カツサンドの判断基準を数字にした軽量版ロジックです。予想は参考用で、的中を保証するものではありません。

{% assign days = site.data.shisu | group_by: "date" | sort: "name" | reverse %}
{% assign latest = days | first %}
{% if latest %}
<section class="stats-box">
  <h2>{{ latest.name | date: "%Y年%-m月%-d日" }}の指数</h2>
  {% assign races = latest.items | group_by: "race" %}
  {% for r in races %}
  <h3>{{ r.name }}</h3>
  <table class="shisu-table">
    <tr><th>順位</th><th>馬番</th><th>馬名</th><th>指数</th><th>内訳（近走/コース/騎手/血統/人気）</th></tr>
    {% assign sorted = r.items | sort: "score" | reverse %}
    {% for e in sorted %}
    <tr><td>{{ forloop.index }}</td><td>{{ e.number }}</td><td>{{ e.horse }}</td><td><strong>{{ e.score }}</strong></td><td>{{ e.breakdown }}</td></tr>
    {% endfor %}
  </table>
  {% endfor %}
</section>
{% else %}
<p>指数は明朝から掲載します。</p>
{% endif %}

指数の付け方：近走30点・コース実績20点・騎手20点・血統適性15点・人気15点の合計100点満点。結果が出たら、指数1位の的中率を通算成績に記録します。
