---
layout: page
title: projects
permalink: /projects/
description: Selected Data Science, Machine Learning, and Engineering projects.
nav: true
nav_order: 1
display_categories: [data-science, engineering]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{% if site.projects.size == 0 %}
  <p>
    Detailed project write-ups covering my Machine Learning, Deep Learning, Computer Vision, and Engineering work are coming soon.
    In the meantime, you can explore my repositories on <a href="https://github.com/Kelian0" target="_blank" rel="noopener noreferrer">GitHub</a> or check my <a href="{{ '/cv/' | relative_url }}">CV</a>.
  </p>
{% elsif site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
    {% assign categorized_projects = site.projects | where: "category", category %}
    {% if categorized_projects.size > 0 %}
      <a id="{{ category }}" href=".#{{ category }}">
        <h2 class="category">{{ category }}</h2>
      </a>
      {% assign sorted_projects = categorized_projects | sort: "importance" %}
      <!-- Generate cards for each project -->
      {% if page.horizontal %}
        <div class="container">
          <div class="row row-cols-1 row-cols-md-2">
            {% for project in sorted_projects %}
              {% include projects_horizontal.liquid %}
            {% endfor %}
          </div>
        </div>
      {% else %}
        <div class="row row-cols-1 row-cols-md-3">
          {% for project in sorted_projects %}
            {% include projects.liquid %}
          {% endfor %}
        </div>
      {% endif %}
    {% endif %}
  {% endfor %}
{% else %}
  <!-- Display projects without categories -->
  {% assign sorted_projects = site.projects | sort: "importance" %}
  {% if page.horizontal %}
    <div class="container">
      <div class="row row-cols-1 row-cols-md-2">
        {% for project in sorted_projects %}
          {% include projects_horizontal.liquid %}
        {% endfor %}
      </div>
    </div>
  {% else %}
    <div class="row row-cols-1 row-cols-md-3">
      {% for project in sorted_projects %}
        {% include projects.liquid %}
      {% endfor %}
    </div>
  {% endif %}
{% endif %}
</div>
