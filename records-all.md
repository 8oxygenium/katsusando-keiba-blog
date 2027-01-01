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

## 的中ラッシュの馬連予想

的中ラッシュに入力して予想が出たレースだけ、ソフトの馬番連勝（馬連）の組み合わせを記録しています。払戻は的中した組み合わせの馬連払戻（100円あたり）です。

{% assign rs_done = site.data.rush_ledger | where_exp: "r", "r.pending != true" %}
{% assign rs_races = rs_done | size %}
{% assign rs_hits = rs_done | where: "hit", true | size %}
{% assign rs_returned = 0 %}
{% for r in rs_done %}{% assign rs_returned = rs_returned | plus: r.returned %}{% endfor %}
通算 **{{ rs_races }}戦{{ rs_hits }}的中**、払戻累積 **{{ rs_returned }}円**。

{% assign rs_sorted = site.data.rush_ledger | sort: "date" | reverse %}
{% for r in rs_sorted  %}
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
