---
layout: page
title: projects
permalink: /projects/
description: Selected Data Science, Reinforcement Learning, Computer Vision, and Engineering projects.
nav: true
nav_order: 1
---

{%- assign data_projects = site.data.projects -%}
{%- assign sorted_collection = site.projects | sort: "importance" -%}
{%- assign known_urls = "|" -%}
{%- for p in data_projects -%}
  {%- if p.detail_url -%}
    {%- assign known_urls = known_urls | append: p.detail_url | append: "|" -%}
  {%- endif -%}
{%- endfor -%}

{%- assign all_tags = "" -%}
{%- for project in data_projects -%}
  {%- for tag in project.tags -%}
    {%- assign slug = tag | slugify -%}
    {%- assign check = "|" | append: slug | append: "|" -%}
    {%- unless all_tags contains check -%}
      {%- assign all_tags = all_tags | append: check -%}
    {%- endunless -%}
  {%- endfor -%}
{%- endfor -%}
{%- for project in sorted_collection -%}
  {%- assign url_check = "|" | append: project.url | append: "|" -%}
  {%- unless known_urls contains url_check -%}
    {%- for tag in project.tags -%}
      {%- assign slug = tag | slugify -%}
      {%- assign check = "|" | append: slug | append: "|" -%}
      {%- unless all_tags contains check -%}
        {%- assign all_tags = all_tags | append: check -%}
      {%- endunless -%}
    {%- endfor -%}
  {%- endunless -%}
{%- endfor -%}
{%- assign unique_tags = all_tags | split: "|" -%}

<div class="kp-filter-bar" id="kp-project-filters" role="toolbar" aria-label="Filter projects by tag">
  <button type="button" class="kp-filter-btn is-active" data-filter="all">All</button>
  {%- for t in unique_tags -%}
    {%- if t != "" -%}
      <button type="button" class="kp-filter-btn" data-filter="{{ t }}">{{ t }}</button>
    {%- endif -%}
  {%- endfor -%}
</div>

<div class="kp-project-grid" id="kp-project-grid">
  {%- for project in data_projects -%}
    {% include project_card.liquid project=project variant="projects" %}
  {%- endfor -%}

  {%- for project in sorted_collection -%}
    {%- assign url_check = "|" | append: project.url | append: "|" -%}
    {%- unless known_urls contains url_check -%}
      {% include project_card.liquid project=project variant="projects" %}
    {%- endunless -%}
  {%- endfor -%}
</div>

<script>
  (function () {
    var buttons = document.querySelectorAll('#kp-project-filters .kp-filter-btn');
    var cards = document.querySelectorAll('#kp-project-grid .kp-project-card');
    function applyFilter(tag) {
      var target = (tag || 'all').toLowerCase();
      buttons.forEach(function (btn) {
        btn.classList.toggle('is-active', btn.getAttribute('data-filter') === target);
      });
      cards.forEach(function (card) {
        var tags = (card.getAttribute('data-tags') || '').split(/\s+/);
        card.style.display = (target === 'all' || tags.indexOf(target) !== -1) ? '' : 'none';
      });
    }
    buttons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        applyFilter(btn.getAttribute('data-filter'));
      });
    });
    var initial = new URLSearchParams(window.location.search).get('tag');
    if (initial) applyFilter(initial);
  })();
</script>
