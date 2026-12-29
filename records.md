---
layout: page
title: 3連単 通算成績
permalink: /records/
---

{% assign races = site.data.ledger | size %}
{% assign hits = site.data.ledger | where: "hit", true | size %}
{% assign misses = races | minus: hits %}
{% assign returned = 0 %}
{% for r in site.data.ledger %}{% assign returned = returned | plus: r.returned %}{% endfor %}

カツサンドの3連単予想（1点）の通算成績です。外れた予想も省かずに載せています。
払戻は1レース100円換算で、的中したレースの払戻だけを累積しています。

<section class="stats-box">
  <h2>通算成績</h2>
  <div class="stats-grid">
    <div class="stat"><span class="stat-num">{{ races }}</span><span class="stat-label">戦</span></div>
    <div class="stat"><span class="stat-num">{{ hits }}</span><span class="stat-label">的中</span></div>
    <div class="stat"><span class="stat-num">{{ misses }}</span><span class="stat-label">不的中</span></div>
    <div class="stat"><span class="stat-num">{% if races > 0 %}{{ hits | times: 100.0 | divided_by: races | round: 1 }}%{% else %}—{% endif %}</span><span class="stat-label">的中率</span></div>
    <div class="stat"><span class="stat-num">{{ returned | divided_by: 1 }}</span><span class="stat-label">払戻累積（円）</span></div>
    <div class="stat"><span class="stat-num">{% if races > 0 %}{{ returned | times: 1.0 | divided_by: races | round: 1 }}%{% else %}—{% endif %}</span><span class="stat-label">回収率</span></div>
  </div>
</section>

## レースごとの記録

{% assign sorted = site.data.ledger | sort: "date" | reverse %}
{% for r in sorted %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %} [結果記事]({{ r.url | relative_url }})
{% endfor %}
