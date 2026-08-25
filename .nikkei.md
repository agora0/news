---
title: 日経新聞
layout: page
permalink: /nikkei/
---
{% for category in site.categories %}
  {% if category.first == "nikkei" %}
  <div>
    {% for post in category.last %}
    <span class="postdate">{{ post.date | preserve_timezones }}</span> • <span class="author">NIKKEI</span>
    <h4><a href="{{site.url}}{{site.baseurl}}{{ post.url }}">{{ post.title }}</a></h4>
    {% endfor %}
  </div>
  {% endif %}
{% endfor %}

