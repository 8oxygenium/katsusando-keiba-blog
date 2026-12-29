---
layout: page
title: 3連単 通算成績（全記録）
permalink: /records/all/
---

[← 通算成績へ戻る]({{ '/records/' | relative_url }})

## カツサンドの3連単

{% assign sorted = site.data.ledger | sort: "date" | reverse %}
{% for r in sorted %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %} [結果記事]({{ r.url | relative_url }})
{% endfor %}

## DX馬券王の予想着順

{% assign dx_sorted = site.data.dx_ledger | sort: "date" | reverse %}
{% for r in dx_sorted %}
- **{{ r.date | date: "%Y年%-m月%-d日" }} {{ r.race }}**：予想 {{ r.prediction }} ／ 結果 {{ r.result }}（払戻 {{ r.payout }}円）― {% if r.hit %}**的中**（+{{ r.returned }}円）{% else %}外れ{% endif %}
{% endfor %}

## 競馬貴族の予想着順

{% assign kz_sorted = site.data.kizoku_ledger | sort: "date" | reverse %}
{% for r in kz_sorted %}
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
