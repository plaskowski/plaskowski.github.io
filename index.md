---
layout: default
title: Piotr Laskowski
---

{% assign note = site.pages | where: "path", "notes/agentic-coding-pains-catalog.md" | first %}
<p class="section-label">Notes</p>

<div class="essay-card">
  <a class="card-link" href="/notes/agentic-coding-pains-catalog/" aria-label="{{ note.title }}"></a>
  <h2>{{ note.title }}</h2>
  <p class="subtitle">{{ note.description }}</p>
  <p class="meta">{{ note.date | date: "%B %-d, %Y" }}</p>
</div>
