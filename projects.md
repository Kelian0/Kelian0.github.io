---
layout: page
title: Projects
subtitle: Selected Data Science, Machine Learning, and Engineering projects.
permalink: /projects/
---

{%- assign sorted_projects = site.projects | sort: "date" | reverse -%}

{%- if sorted_projects.size > 0 -%}
  {%- assign categories_list = "" -%}
  {%- for project in sorted_projects -%}
    {%- if project.category -%}
      {%- assign check = "|" | append: project.category | append: "|" -%}
      {%- unless categories_list contains check -%}
        {%- assign categories_list = categories_list | append: check -%}
      {%- endunless -%}
    {%- endif -%}
  {%- endfor -%}
  {%- assign unique_categories = categories_list | split: "|" -%}

  <div class="filter-bar" role="tablist" aria-label="Filter projects by category">
    <button type="button" class="filter-pill is-active" data-filter="all" role="tab" aria-selected="true">
      All ({{ sorted_projects.size }})
    </button>
    {%- for cat in unique_categories -%}
      {%- if cat != "" -%}
        <button type="button" class="filter-pill" data-filter="{{ cat | slugify }}" role="tab" aria-selected="false">
          {{ cat | escape }}
        </button>
      {%- endif -%}
    {%- endfor -%}
  </div>

  <div class="project-grid" id="project-grid">
    {%- for project in sorted_projects -%}
      <article class="project-card" data-category="{{ project.category | default: 'general' | slugify }}">
        <div class="project-card-top">
          {%- if project.category -%}
            <span class="badge badge-accent">{{ project.category | escape }}</span>
          {%- endif -%}
          <span class="project-date">
            {%- if project.period -%}
              {{ project.period | escape }}
            {%- elsif project.date -%}
              {{ project.date | date: "%Y" }}
            {%- endif -%}
          </span>
        </div>

        <h3 class="project-card-title">
          <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
        </h3>

        <p class="project-card-summary">
          {%- if project.summary -%}
            {{ project.summary | escape }}
          {%- else -%}
            {{ project.excerpt | strip_html | truncate: 150 }}
          {%- endif -%}
        </p>

        {%- if project.stack and project.stack.size > 0 -%}
          <div class="tech-stack">
            {%- for tech in project.stack limit: 5 -%}
              <span class="tech-pill">{{ tech | escape }}</span>
            {%- endfor -%}
          </div>
        {%- endif -%}

        <div class="project-card-footer">
          <a class="card-link" href="{{ project.url | relative_url }}">
            Read details <i class="fas fa-arrow-right" aria-hidden="true"></i>
          </a>
          <div class="card-external-links">
            {%- if project.repo -%}
              <a href="{{ project.repo }}" target="_blank" rel="noopener noreferrer" aria-label="GitHub repository for {{ project.title | escape }}" title="GitHub">
                <i class="fab fa-github" aria-hidden="true"></i>
              </a>
            {%- endif -%}
            {%- if project.demo -%}
              <a href="{{ project.demo }}" target="_blank" rel="noopener noreferrer" aria-label="Live demo for {{ project.title | escape }}" title="Demo">
                <i class="fas fa-arrow-up-right-from-square" aria-hidden="true"></i>
              </a>
            {%- endif -%}
            {%- if project.report -%}
              <a href="{{ project.report }}" target="_blank" rel="noopener noreferrer" aria-label="Report for {{ project.title | escape }}" title="Report / PDF">
                <i class="far fa-file-pdf" aria-hidden="true"></i>
              </a>
            {%- endif -%}
          </div>
        </div>
      </article>
    {%- endfor -%}
  </div>

  <script>
    (function() {
      var buttons = document.querySelectorAll('.filter-pill');
      var cards = document.querySelectorAll('#project-grid .project-card');
      buttons.forEach(function(btn) {
        btn.addEventListener('click', function() {
          var filter = btn.getAttribute('data-filter');
          buttons.forEach(function(b) {
            b.classList.remove('is-active');
            b.setAttribute('aria-selected', 'false');
          });
          btn.classList.add('is-active');
          btn.setAttribute('aria-selected', 'true');
          cards.forEach(function(card) {
            var match = filter === 'all' || card.getAttribute('data-category') === filter;
            card.style.display = match ? '' : 'none';
          });
        });
      });
    })();
  </script>
{%- else -%}
  <div class="empty-state-card">
    <div class="empty-state-icon">
      <i class="fas fa-layer-group" aria-hidden="true"></i>
    </div>
    <h2>Project write-ups coming soon</h2>
    <p>
      Detailed case studies covering my Machine Learning, Deep Learning, Computer Vision, and Engineering projects are currently being prepared.
      In the meantime, feel free to browse my repositories on GitHub.
    </p>
    <div class="action-buttons">
      <a class="btn btn-primary" href="https://github.com/Kelian0" target="_blank" rel="noopener noreferrer">
        <i class="fab fa-github" aria-hidden="true"></i> Explore GitHub
      </a>
      <a class="btn btn-secondary" href="{{ '/' | relative_url }}">
        <i class="fas fa-arrow-left" aria-hidden="true"></i> View Career
      </a>
    </div>
  </div>
{%- endif -%}
