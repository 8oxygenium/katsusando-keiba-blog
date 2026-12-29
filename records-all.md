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
