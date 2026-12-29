---
layout: page
title: バックナンバー集
permalink: /backnumbers/
---

結果が出た記事の一覧です。予想記事は、結果が出てからこちらへ移動します。

{% for post in site.posts %}
{% if post.status != "pending" %}
- {{ post.date | date: "%Y年%-m月%-d日" }}　[{{ post.categories.first }}] [{{ post.title }}]({{ post.url | relative_url }})
{% endif %}
{% endfor %}
