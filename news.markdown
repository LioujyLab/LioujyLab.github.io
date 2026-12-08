---
layout: page
title: News
permalink: /news/
---

{% for post in site.posts %}
### [{{ post.title }}]({{ post.url | relative_url }})
<p class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</p>

{{ post.excerpt }}

[Read more]({{ post.url | relative_url }})
{% endfor %}
