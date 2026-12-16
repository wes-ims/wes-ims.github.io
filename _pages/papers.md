---
layout: jemdoc
title: "Papers"
permalink: /papers/
redirect_from:
  - /publications/
---

See also my [Google Scholar profile](https://scholar.google.com/citations?user=p-VTb1cAAAAJ&hl=en). An asterisk marks equal contributions.

<!-- These lists are automatic: edit _data/papers.yml to add or change papers -->

## Journal papers

<ol>
{% assign ps = site.data.papers | where: "type", "journal" %}{% for p in ps %}{% include paper.html p=p %}
{% endfor %}</ol>

## Conference papers

<ol>
{% assign ps = site.data.papers | where: "type", "conference" %}{% for p in ps %}{% include paper.html p=p %}
{% endfor %}</ol>
