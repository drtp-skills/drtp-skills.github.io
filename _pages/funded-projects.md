---
title: "Funded Projects"
permalink: /funded-projects/
layout: single
classes: wide
sidebar: false
---


{% assign funded_projects = site.funded_projects
  | sort: "date"
  | reverse
%}


{% for project in funded_projects %}
  <div class="event-item">
    <h3><a href="{{ project.url }}">{{ project.title }}</a></h3>
    <p>{{ project.excerpt }}</p>
    <hr>
  </div>
{% endfor %}


