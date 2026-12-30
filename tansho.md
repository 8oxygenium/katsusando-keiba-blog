---
layout: page
title: 今日の単勝1点
permalink: /tansho/
---

{% assign sorted = site.data.tansho | sort: "date" | reverse %}
{% assign today = sorted | first %}
{% assign done = site.data.tansho | where_exp: "r", "r.pending != true" %}
{% assign races = done | size %}
{% assign hits = done | where: "hit", true | size %}
{% assign returned = 0 %}
{% for r in done %}{% assign returned = returned | plus: r.returned %}{% endfor %}

左上の「カツ」の判子を押した人だけが見られる、毎日1レースだけの単勝買い目です。
その日の対象レースの中から、カツサンドが一番勝ち切ると見た1頭を1点だけ出します。予想は参考用で、的中を保証するものではありません。

<section class="stats-box">
  <h2>{{ today.date | date: "%Y年%-m月%-d日" }}の単勝1点</h2>
  <p><strong>{{ today.race }}</strong></p>
  <p style="font-size:2em; text-align:center; margin:0.4em 0;"><strong>{{ today.pick }}</strong></p>
  <p>{{ today.reason }}</p>
  <p>結果：{{ today.result }}{% if today.pending != true %}（払戻 {{ today.payout }}円）― {% if today.hit %}<strong>的中</strong>{% else %}外れ{% endif %}{% endif %}</p>
</section>

<section class="stats-box">
  <h2>単勝1点の通算成績</h2>
  <div class="stats-grid">
    <div class="stat"><span class="stat-num">{{ races }}</span><span class="stat-label">戦</span></div>
    <div class="stat"><span class="stat-num">{{ hits }}</span><span class="stat-label">的中</span></div>
    <div class="stat"><span class="stat-num">{% if races > 0 %}{{ hits | times: 100.0 | divided_by: races | round: 1 }}%{% else %}—{% endif %}</span><span class="stat-label">的中率</span></div>
    <div class="stat"><span class="stat-num">{{ returned }}</span><span class="stat-label">払戻累積（円）</span></div>
    <div class="stat"><span class="stat-num">{% if races > 0 %}{{ returned | times: 1.0 | divided_by: races | round: 1 }}%{% else %}—{% endif %}</span><span class="stat-label">回収率</span></div>
  </div>
  <p>払戻は1レース100円換算です。結果待ちの分は戦数に入れていません。</p>
</section>

## これまでの記録

{% for r in sorted %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：単勝 {{ r.pick }} ／ {{ r.result }}{% if r.pending != true %}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %}{% endif %}
{% endfor %}
