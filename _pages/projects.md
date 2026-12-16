---
layout: page
title: projects
permalink: /projects/
description: Selected Data Science, Reinforcement Learning, Computer Vision, and Engineering projects.
nav: true
nav_order: 1
---

{%- assign sorted_projects = site.projects | sort: "importance" -%}

<div class="kp-filter-bar" id="kp-project-filters" role="toolbar" aria-label="Filter projects by tag">
  <button type="button" class="kp-filter-btn is-active" data-filter="all">All</button>
  {%- if sorted_projects.size > 0 -%}
    {%- assign all_tags = "" -%}
    {%- for project in sorted_projects -%}
      {%- for tag in project.tags -%}
        {%- assign slug = tag | slugify -%}
        {%- assign check = "|" | append: slug | append: "|" -%}
        {%- unless all_tags contains check -%}
          {%- assign all_tags = all_tags | append: check -%}
        {%- endunless -%}
      {%- endfor -%}
    {%- endfor -%}
    {%- assign unique_tags = all_tags | split: "|" -%}
    {%- for t in unique_tags -%}
      {%- if t != "" -%}
        <button type="button" class="kp-filter-btn" data-filter="{{ t }}">{{ t }}</button>
      {%- endif -%}
    {%- endfor -%}
  {%- else -%}
    <button type="button" class="kp-filter-btn" data-filter="bandits">bandits</button>
    <button type="button" class="kp-filter-btn" data-filter="computer-vision">computer-vision</button>
    <button type="button" class="kp-filter-btn" data-filter="deep-learning">deep-learning</button>
    <button type="button" class="kp-filter-btn" data-filter="time-series">time-series</button>
    <button type="button" class="kp-filter-btn" data-filter="research">research</button>
    <button type="button" class="kp-filter-btn" data-filter="engineering">engineering</button>
  {%- endif -%}
</div>

<div class="kp-project-grid" id="kp-project-grid">
  {%- if sorted_projects.size > 0 -%}
    {%- for project in sorted_projects -%}
      {%- capture tag_slugs -%}{% for tag in project.tags %}{{ tag | slugify }} {% endfor %}{%- endcapture -%}
      <article class="kp-project-card" data-tags="{{ tag_slugs | strip }}">
        <div class="kp-project-top">
          {%- if project.category -%}
            <span class="kp-tag">{{ project.category | escape }}</span>
          {%- endif -%}
        </div>
        <h3 class="kp-project-title">
          <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
        </h3>
        {%- if project.period or project.context -%}
          <div class="kp-meta">
            <span>{{ project.period | escape }}{% if project.period and project.context %} &middot; {% endif %}{{ project.context | escape }}</span>
          </div>
        {%- endif -%}
        {%- if project.description -%}
          <p class="kp-project-desc">{{ project.description | escape }}</p>
        {%- endif -%}
        <div class="kp-project-footer">
          <a class="kp-inline-link" href="{{ project.url | relative_url }}">
            Read details <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
          </a>
          {%- if project.github -%}
            <a class="kp-icon-link" href="{{ project.github }}" target="_blank" rel="noopener noreferrer" aria-label="GitHub repository for {{ project.title | escape }}" title="GitHub">
              <i class="fa-brands fa-github" aria-hidden="true"></i>
            </a>
          {%- endif -%}
        </div>
      </article>
    {%- endfor -%}
  {%- else -%}
    <article class="kp-project-card" id="decentralized-bandits" data-tags="bandits research">
      <div class="kp-project-top">
        <span class="kp-tag">research &middot; bandits</span>
      </div>
      <h3 class="kp-project-title">Collaborative Learning Without Orchestration: Customized and Decentralized Bandits</h3>
      <div class="kp-meta"><span>2025&ndash;2026 &middot; Master Data Science, Universit&eacute; de Lille</span></div>
      <p class="kp-project-desc">
        Research project studying customized and decentralized multi-armed bandit algorithms enabling collaborative learning across agents without central orchestration.
      </p>
      <div class="kp-project-footer">
        <span class="kp-muted-note">Detailed write-up coming soon</span>
      </div>
    </article>

    <article class="kp-project-card" id="biodiversity-vision" data-tags="computer-vision research">
      <div class="kp-project-top">
        <span class="kp-tag">research &middot; computer vision</span>
      </div>
      <h3 class="kp-project-title">Image Analysis for Biodiversity Inventorying</h3>
      <div class="kp-meta"><span>2025&ndash;2026 &middot; Master Data Science, Universit&eacute; de Lille</span></div>
      <p class="kp-project-desc">
        Research study investigating computer vision and image analysis pipelines to support biodiversity inventorying.
      </p>
      <div class="kp-project-footer">
        <span class="kp-muted-note">Detailed write-up coming soon</span>
      </div>
    </article>

    <article class="kp-project-card" id="nikkei-forecasting" data-tags="time-series deep-learning">
      <div class="kp-project-top">
        <span class="kp-tag">time series &middot; deep learning</span>
      </div>
      <h3 class="kp-project-title">Stock Price Forecasting on the Nikkei 225 Index</h3>
      <div class="kp-meta"><span>2025 &middot; Exchange Semester, Doshisha University</span></div>
      <p class="kp-project-desc">
        Financial time-series forecasting on the Nikkei 225 index using LSTM and LLM models.
      </p>
      <div class="kp-project-footer">
        <span class="kp-muted-note">Detailed write-up coming soon</span>
      </div>
    </article>

    <article class="kp-project-card" id="cnn-logo-detection" data-tags="computer-vision deep-learning">
      <div class="kp-project-top">
        <span class="kp-tag">computer vision &middot; cnn</span>
      </div>
      <h3 class="kp-project-title">Logo Detection on Images using CNN Models</h3>
      <div class="kp-meta"><span>2025 &middot; Exchange Semester, Doshisha University</span></div>
      <p class="kp-project-desc">
        Image-based logo detection pipeline built with convolutional neural network models for Advanced Pattern Recognition.
      </p>
      <div class="kp-project-footer">
        <span class="kp-muted-note">Detailed write-up coming soon</span>
      </div>
    </article>

    <article class="kp-project-card" id="solar-foundry" data-tags="engineering">
      <div class="kp-project-top">
        <span class="kp-tag">engineering</span>
      </div>
      <h3 class="kp-project-title">Fresnel-Lens Solar Foundry</h3>
      <div class="kp-meta"><span>Since 2022 &middot; &Eacute;cole Centrale de Lille</span></div>
      <p class="kp-project-desc">
        Team engineering project designing and assembling a solar foundry concentrating solar radiation using three Fresnel lenses.
      </p>
      <div class="kp-project-footer">
        <span class="kp-muted-note">Detailed write-up coming soon</span>
      </div>
    </article>
  {%- endif -%}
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
