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
{% for r in sorted limit: 3 %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %} [結果記事]({{ r.url | relative_url }})
{% endfor %}

## DX馬券王の予想着順

DX馬券王に入力して予想着順が出たレースだけ、上位3頭を3連単として記録しています（毎レースではありません）。

{% assign dx_races = site.data.dx_ledger | size %}
{% assign dx_hits = site.data.dx_ledger | where: "hit", true | size %}
{% assign dx_returned = 0 %}
{% for r in site.data.dx_ledger %}{% assign dx_returned = dx_returned | plus: r.returned %}{% endfor %}
通算 **{{ dx_races }}戦{{ dx_hits }}的中**、払戻累積 **{{ dx_returned }}円**（1レース100円換算）。

{% assign dx_sorted = site.data.dx_ledger | sort: "date" | reverse %}
{% for r in dx_sorted limit: 3 %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %}
{% endfor %}

## 競馬貴族の予想着順

競馬貴族に入力して予想着順が出たレースだけ、上位3頭を3連単として記録しています（毎レースではありません）。

{% assign kz_done = site.data.kizoku_ledger | where_exp: "r", "r.pending != true" %}
{% assign kz_races = kz_done | size %}
{% assign kz_hits = kz_done | where: "hit", true | size %}
{% assign kz_returned = 0 %}
{% for r in kz_done %}{% assign kz_returned = kz_returned | plus: r.returned %}{% endfor %}
通算 **{{ kz_races }}戦{{ kz_hits }}的中**、払戻累積 **{{ kz_returned }}円**（1レース100円換算）。

{% assign kz_sorted = site.data.kizoku_ledger | sort: "date" | reverse %}
{% for r in kz_sorted limit: 3 %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }}{% if r.pending %} ― 結果待ち{% else %} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %}{% endif %}
{% endfor %}

[過去の記録をすべて見る →]({{ '/records/all/' | relative_url }})


## 的中ラッシュの馬連予想

的中ラッシュに入力して予想が出たレースだけ、ソフトの馬番連勝（馬連）の組み合わせを記録しています。払戻は的中した組み合わせの馬連払戻（100円あたり）です。

{% assign rs_done = site.data.rush_ledger | where_exp: "r", "r.pending != true" %}
{% assign rs_races = rs_done | size %}
{% assign rs_hits = rs_done | where: "hit", true | size %}
{% assign rs_returned = 0 %}
{% for r in rs_done %}{% assign rs_returned = rs_returned | plus: r.returned %}{% endfor %}
通算 **{{ rs_races }}戦{{ rs_hits }}的中**、払戻累積 **{{ rs_returned }}円**。

{% assign rs_sorted = site.data.rush_ledger | sort: "date" | reverse %}
{% for r in rs_sorted limit: 3 %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }}{% if r.pending %} ― 結果待ち{% else %} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %}{% endif %}
{% endfor %}


## SPAT4LOTO（トリプル馬単）週1検証

週に1回、南関の最終3レースで、カツサンドと各ゲームソフトの予想着順1位→2位を馬単1点として検証します。何レース目まで生き残ったかを記録します。

{% if site.data.spat4_ledger.size == 0 %}
まだ検証は始まっていません。
{% else %}
{% assign sp_sorted = site.data.spat4_ledger | sort: "date" | reverse %}
{% for r in sp_sorted %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.track }}**（キャリーオーバー {{ r.carryover }}円）：{% for pick in r.picks %}{{ pick[0] }} {{ pick[1] }}（{{ r.survived[pick[0]] }}レース目まで）{% unless forloop.last %}／{% endunless %}{% endfor %}{% if r.hit %} ― **的中**{% endif %}
{% endfor %}
{% endif %}
