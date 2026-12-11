---
layout: page
title: News
---

{% for item in site.data.news %}
* **{{ item.date }}:** {{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}
{%- endfor %}
