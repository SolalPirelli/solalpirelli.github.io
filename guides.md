---
title: Guides
---

{% assign sorted_guides = site.guides | sort: "order" %}
{% for item in sorted_guides %}
{% unless item.hidden %}
## [{{ item.title }}](/guides/{{ item.slug }})
{{ item.description }}
{% endunless %}
{% endfor %}
