---
layout: jemdoc
title: "Wesleyan Integrated Microsystems Lab"
permalink: /
redirect_from:
  - /about/
  - /about.html
---

<!-- To change the photo, upload a new image over images/profile.jpg -->
<div class="imgtable">
<img src="/images/profile.jpg" alt="Ved Gund">
<div>
<p><b>Ved Gund</b><br>
Assistant Professor<br>
<a href="https://www.wesleyan.edu/about/directory/profile.html?id=vgund">College of Design and Engineering Studies</a><br>
Wesleyan University</p>
<p>265 Church St, Room 543<br>
Middletown, CT 06459<br>
<a href="mailto:vgund@wesleyan.edu">vgund@wesleyan.edu</a><br>
<a href="https://scholar.google.com/citations?user=p-VTb1cAAAAJ&amp;hl=en">Google Scholar</a></p>
</div>
</div>

## Recent publications

<!-- This list is automatic: the 5 newest entries from _data/papers.yml and
     _data/patents.yml combined. To show more or fewer, change both 5s below. -->
{% assign papers = site.data.papers | slice: 0, 5 %}
{% assign years = site.data.patents | concat: papers | group_by: "year" | sort: "name" | reverse %}
{% assign shown = 0 %}
<ul>
{% for y in years %}{% for p in y.items %}{% if shown < 5 %}<li>{{ p.authors }}, <a href="{{ p.url }}">{{ p.title }}</a>, {{ p.year }}</li>
{% assign shown = shown | plus: 1 %}{% endif %}{% endfor %}{% endfor %}</ul>
