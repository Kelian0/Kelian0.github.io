---
layout: page
title: Resources
subtitle: Downloadable documents, resume materials, and quick links.
permalink: /resources/
---

<div class="resource-grid">
  {%- for post in site.categories.resources -%}
    <article class="resource-card">
      <div class="resource-card-icon" aria-hidden="true">
        <i class="far fa-id-card"></i>
      </div>
      <div class="resource-card-body">
        <h3>
          <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
        </h3>
        {%- if post.excerpt -%}
          <div class="resource-excerpt">{{ post.excerpt }}</div>
        {%- endif -%}
      </div>
    </article>
  {%- endfor -%}
</div>
