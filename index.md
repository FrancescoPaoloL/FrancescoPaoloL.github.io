---
layout: default
title: Home - Francesco Paolo Lezza
---
<ul>
  <!-- About is a standalone page (about.md), linked directly -->
  <li>
    <a href="{{ '/about/' | relative_url }}">About me</a>
  </li>

  {% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

  {% for year_group in posts_by_year %}
    <li>
      <strong>{{ year_group.name }}</strong>
      <ul>
        {% for post in year_group.items %}
          <li>
            <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            <small> - {{ post.date | date: "%B %-d, %Y" }}</small>
          </li>
        {% endfor %}
      </ul>
    </li>
  {% endfor %}
</ul>
