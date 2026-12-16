---
layout: default
title: Research & Projects
permalink: /projects/
description: Selected Data Science, Machine Learning, Reinforcement Learning, Computer Vision, and Engineering projects.
nav: true
nav_order: 1
---

<div class="ed-page">
  <header class="ed-page-header">
    <h1 class="ed-page-title">Research &amp; Projects</h1>
    <p class="ed-page-subtitle">
      Selected work in machine learning, reinforcement learning, computer vision, and applied engineering.
    </p>
  </header>

  {%- assign sorted_projects = site.projects | sort: "importance" -%}

  <div class="ed-filter-bar" id="project-filters" role="toolbar" aria-label="Filter projects by tag">
    <button type="button" class="ed-filter-btn is-active" data-filter="all">All</button>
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
          <button type="button" class="ed-filter-btn" data-filter="{{ t }}">{{ t }}</button>
        {%- endif -%}
      {%- endfor -%}
    {%- else -%}
      <button type="button" class="ed-filter-btn" data-filter="bandits">bandits</button>
      <button type="button" class="ed-filter-btn" data-filter="reinforcement-learning">reinforcement-learning</button>
      <button type="button" class="ed-filter-btn" data-filter="computer-vision">computer-vision</button>
      <button type="button" class="ed-filter-btn" data-filter="deep-learning">deep-learning</button>
      <button type="button" class="ed-filter-btn" data-filter="time-series">time-series</button>
      <button type="button" class="ed-filter-btn" data-filter="llm">llm</button>
      <button type="button" class="ed-filter-btn" data-filter="research">research</button>
      <button type="button" class="ed-filter-btn" data-filter="data-science">data-science</button>
      <button type="button" class="ed-filter-btn" data-filter="engineering">engineering</button>
      <button type="button" class="ed-filter-btn" data-filter="hardware">hardware</button>
    {%- endif -%}
  </div>

  <div class="post-list" id="projects-archive-list">
    {%- if sorted_projects.size > 0 -%}
      {%- for project in sorted_projects -%}
        {%- capture tag_slugs -%}{% for tag in project.tags %}{{ tag | slugify }} {% endfor %}{%- endcapture -%}
        <article class="post-box" data-tags="{{ tag_slugs | strip }}">
          <h2 class="post-title">
            <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
          </h2>
          {%- if project.period or project.context -%}
            <div class="post-date">
              {{ project.period | escape }}{% if project.period and project.context %} &middot; {% endif %}{{ project.context | escape }}
            </div>
          {%- endif -%}
          {%- if project.description -%}
            <p>{{ project.description | escape }}</p>
          {%- endif -%}
          <div class="post-meta-row">
            <div class="card-actions">
              {%- if project.github -%}
                <a class="inline-action" href="{{ project.github }}" target="_blank" rel="noopener noreferrer">GitHub</a>
              {%- endif -%}
              {%- if project.report -%}
                <a class="inline-action" href="{{ project.report }}" target="_blank" rel="noopener noreferrer">PDF Report</a>
              {%- endif -%}
            </div>
            <a class="ellipsis-link" href="{{ project.url | relative_url }}"><span class="ellipsis">Read Project Page &rarr;</span></a>
          </div>
          {%- if project.tags and project.tags.size > 0 -%}
            <div class="taglist">
              <span class="tag-label">Tags:</span>
              {%- for tag in project.tags -%}
                <button type="button" class="tag tag-btn" data-filter="{{ tag | slugify }}">{{ tag | escape }}</button>
              {%- endfor -%}
            </div>
          {%- endif -%}
        </article>
      {%- endfor -%}
    {%- else -%}
      <p class="ed-note-banner">
        Detailed individual case studies (methodology, metrics, figures, and repositories) are currently being prepared. Below is an overview of key research and engineering projects from my studies.
      </p>

      <article class="post-box" id="decentralized-bandits" data-tags="bandits reinforcement-learning research">
        <h2 class="post-title">Collaborative Learning Without Orchestration: Customized and Decentralized Bandits</h2>
        <div class="post-date">2025&ndash;2026 &middot; Research Project &middot; Master Data Science, Universit&eacute; de Lille</div>
        <p>
          Research study on decentralized multi-armed bandit algorithms for customized collaborative learning across distributed agents without central orchestration.
        </p>
        <div class="taglist">
          <span class="tag-label">Tags:</span>
          <button type="button" class="tag tag-btn" data-filter="bandits">bandits</button>
          <button type="button" class="tag tag-btn" data-filter="reinforcement-learning">reinforcement-learning</button>
          <button type="button" class="tag tag-btn" data-filter="research">research</button>
        </div>
      </article>

      <article class="post-box" id="biodiversity-vision" data-tags="computer-vision research data-science">
        <h2 class="post-title">Image Analysis for Biodiversity Inventorying</h2>
        <div class="post-date">2025&ndash;2026 &middot; Research Project &middot; Master Data Science, Universit&eacute; de Lille</div>
        <p>
          Research study investigating computer vision and image analysis methods for biodiversity inventorying
          as part of the Centrale Lille &amp; Universit&eacute; de Lille Master Data Science double degree.
        </p>
        <div class="taglist">
          <span class="tag-label">Tags:</span>
          <button type="button" class="tag tag-btn" data-filter="computer-vision">computer-vision</button>
          <button type="button" class="tag tag-btn" data-filter="research">research</button>
          <button type="button" class="tag tag-btn" data-filter="data-science">data-science</button>
        </div>
      </article>

      <article class="post-box" id="nikkei-forecasting" data-tags="time-series deep-learning llm">
        <h2 class="post-title">Stock Price Forecasting on the Nikkei 225 Index</h2>
        <div class="post-date">2025 &middot; Exchange Semester &middot; Doshisha University, Kyoto</div>
        <p>
          Time-series forecasting on the Nikkei 225 index leveraging <span class="small-caps">lstm</span>
          and <span class="small-caps">llm</span> approaches during my academic exchange in Kyoto.
        </p>
        <div class="taglist">
          <span class="tag-label">Tags:</span>
          <button type="button" class="tag tag-btn" data-filter="time-series">time-series</button>
          <button type="button" class="tag tag-btn" data-filter="deep-learning">deep-learning</button>
          <button type="button" class="tag tag-btn" data-filter="llm">llm</button>
        </div>
      </article>

      <article class="post-box" id="cnn-logo-detection" data-tags="computer-vision deep-learning">
        <h2 class="post-title">Logo Detection on Images using <span class="small-caps">cnn</span> Models</h2>
        <div class="post-date">2025 &middot; Exchange Semester &middot; Doshisha University, Kyoto</div>
        <p>
          Image-based logo detection pipeline built with convolutional neural network (<span class="small-caps">cnn</span>)
          models as part of Advanced Pattern Recognition coursework.
        </p>
        <div class="taglist">
          <span class="tag-label">Tags:</span>
          <button type="button" class="tag tag-btn" data-filter="computer-vision">computer-vision</button>
          <button type="button" class="tag tag-btn" data-filter="deep-learning">deep-learning</button>
        </div>
      </article>

      <article class="post-box" id="solar-foundry" data-tags="engineering hardware">
        <h2 class="post-title">Fresnel-Lens Solar Foundry</h2>
        <div class="post-date">Since 2022 &middot; Engineering Team Project &middot; &Eacute;cole Centrale de Lille</div>
        <p>
          Team engineering project to design and assemble a solar foundry using three Fresnel lenses
          to focus solar radiation for thermal applications.
        </p>
        <div class="taglist">
          <span class="tag-label">Tags:</span>
          <button type="button" class="tag tag-btn" data-filter="engineering">engineering</button>
          <button type="button" class="tag tag-btn" data-filter="hardware">hardware</button>
        </div>
      </article>
    {%- endif -%}
  </div>

  <div class="archive-link-wrap">
    <a class="archive-link" href="{{ '/' | relative_url }}">&larr; Back to Index</a>
  </div>
</div>

<script>
  (function () {
    var filterButtons = document.querySelectorAll('#project-filters .ed-filter-btn');
    var items = document.querySelectorAll('#projects-archive-list .post-box');
    var inlineTagBtns = document.querySelectorAll('#projects-archive-list .tag-btn');

    function applyFilter(tag) {
      var target = (tag || 'all').toLowerCase();
      filterButtons.forEach(function (btn) {
        btn.classList.toggle('is-active', btn.getAttribute('data-filter') === target);
      });
      items.forEach(function (item) {
        var tags = (item.getAttribute('data-tags') || '').split(/\s+/);
        var match = target === 'all' || tags.indexOf(target) !== -1;
        item.style.display = match ? '' : 'none';
      });
    }

    filterButtons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var tag = btn.getAttribute('data-filter');
        applyFilter(tag);
        if (window.history && window.history.replaceState) {
          var url = tag === 'all' ? window.location.pathname : window.location.pathname + '?tag=' + encodeURIComponent(tag);
          window.history.replaceState(null, '', url);
        }
      });
    });

    inlineTagBtns.forEach(function (btn) {
      btn.addEventListener('click', function () {
        applyFilter(btn.getAttribute('data-filter'));
      });
    });

    var params = new URLSearchParams(window.location.search);
    var initialTag = params.get('tag');
    if (initialTag) {
      applyFilter(initialTag);
    }
  })();
</script>
