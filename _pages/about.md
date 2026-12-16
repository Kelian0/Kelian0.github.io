---
layout: default
title: career
permalink: /
---

<section class="kp-hero">
  <div class="kp-kicker">
    <i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>
    <span>Centrale Lille &middot; Universit&eacute; de Lille</span>
  </div>
  <h1 class="kp-hero-title">Hi, I&rsquo;m K&eacute;lian Pons</h1>
  <p class="kp-hero-summary">
    Engineering student at <strong>Centrale Lille</strong> pursuing a double degree in
    <strong>Master Data Science</strong> at <strong>Universit&eacute; de Lille</strong>,
    focused on machine learning, deep learning, computer vision, signal processing, and applied engineering.
  </p>
  <div class="kp-actions">
    <a class="kp-btn kp-btn-primary" href="{{ '/projects/' | relative_url }}">
      <i class="fa-solid fa-layer-group" aria-hidden="true"></i> Explore Projects
    </a>
    <a class="kp-btn kp-btn-secondary" href="{{ '/cv/' | relative_url }}">
      <i class="fa-regular fa-file-lines" aria-hidden="true"></i> Full CV
    </a>
    <a class="kp-btn kp-btn-secondary" href="{{ '/resources/' | relative_url }}">
      <i class="fa-regular fa-id-card" aria-hidden="true"></i> Resources
    </a>
    <a class="kp-btn kp-btn-ghost" href="https://github.com/Kelian0" target="_blank" rel="noopener noreferrer">
      <i class="fa-brands fa-github" aria-hidden="true"></i> GitHub
    </a>
  </div>
</section>

{%- assign sorted_projects = site.projects | sort: "importance" -%}

<section class="kp-section" id="projects">
  <div class="kp-section-head">
    <h2 class="kp-section-title">
      <span class="kp-section-icon"><i class="fa-solid fa-code" aria-hidden="true"></i></span>
      Projects
    </h2>
    <a class="kp-section-link" href="{{ '/projects/' | relative_url }}">
      View all <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
    </a>
  </div>

  {%- if sorted_projects.size > 0 -%}
    <div class="kp-project-grid">
      {%- for project in sorted_projects limit: 4 -%}
        <article class="kp-project-card">
          <div class="kp-project-top">
            {%- if project.category -%}
              <span class="kp-tag">{{ project.category | escape }}</span>
            {%- endif -%}
          </div>
          <h3 class="kp-project-title">
            <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
          </h3>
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
    </div>
  {%- else -%}
    <div class="kp-teaser">
      <div class="kp-teaser-body">
        <h3>Dedicated project showcase coming soon</h3>
        <p>
          Detailed case studies covering Machine Learning, Computer Vision, Deep Learning, and Engineering work will be published here shortly.
        </p>
      </div>
      <a class="kp-btn kp-btn-secondary" href="{{ '/projects/' | relative_url }}">
        Go to Projects <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
      </a>
    </div>
  {%- endif -%}
</section>

{%- assign cv_sections = site.data.cv.cv.sections -%}

{%- if cv_sections.Experience and cv_sections.Experience.size > 0 -%}
  <section class="kp-section" id="experience">
    <div class="kp-section-head">
      <h2 class="kp-section-title">
        <span class="kp-section-icon"><i class="fa-solid fa-briefcase" aria-hidden="true"></i></span>
        Experience
      </h2>
    </div>

    <ul class="kp-timeline">
      {%- for item in cv_sections.Experience -%}
        <li class="kp-timeline-item">
          <span class="kp-timeline-dot" aria-hidden="true"></span>
          <div class="kp-timeline-card">
            <div class="kp-timeline-top">
              <div>
                <h3 class="kp-timeline-role">{{ item.position | escape }}</h3>
                <div class="kp-timeline-org">{{ item.company | escape }}</div>
              </div>
              <span class="kp-date-badge">
                {{ item.start_date }}{% if item.end_date %} &ndash; {{ item.end_date }}{% endif %}
              </span>
            </div>

            {%- if item.location -%}
              <div class="kp-meta">
                <span><i class="fa-solid fa-location-dot" aria-hidden="true"></i> {{ item.location | escape }}</span>
              </div>
            {%- endif -%}

            {%- if item.highlights and item.highlights.size > 0 -%}
              <ul class="kp-highlights">
                {%- for bullet in item.highlights -%}
                  <li>{{ bullet | escape }}</li>
                {%- endfor -%}
              </ul>
            {%- endif -%}
          </div>
        </li>
      {%- endfor -%}
    </ul>
  </section>
{%- endif -%}

{%- if cv_sections.Education and cv_sections.Education.size > 0 -%}
  <section class="kp-section" id="education">
    <div class="kp-section-head">
      <h2 class="kp-section-title">
        <span class="kp-section-icon"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i></span>
        Education
      </h2>
    </div>

    <ul class="kp-timeline">
      {%- for item in cv_sections.Education -%}
        <li class="kp-timeline-item">
          <span class="kp-timeline-dot" aria-hidden="true"></span>
          <div class="kp-timeline-card">
            <div class="kp-timeline-top">
              <div>
                <h3 class="kp-timeline-role">
                  {{ item.studyType | escape }}{% if item.area %} &mdash; {{ item.area | escape }}{% endif %}
                </h3>
                <div class="kp-timeline-org">{{ item.institution | escape }}</div>
              </div>
              <span class="kp-date-badge">
                {{ item.start_date }}{% if item.end_date %} &ndash; {{ item.end_date }}{% endif %}
              </span>
            </div>

            {%- if item.location -%}
              <div class="kp-meta">
                <span><i class="fa-solid fa-location-dot" aria-hidden="true"></i> {{ item.location | escape }}</span>
              </div>
            {%- endif -%}

            {%- if item.courses -%}
              <p class="kp-courses"><strong>Selected courses:</strong> {{ item.courses | escape }}</p>
            {%- endif -%}

            {%- if item.highlights and item.highlights.size > 0 -%}
              <ul class="kp-highlights">
                {%- for bullet in item.highlights -%}
                  <li>{{ bullet | escape }}</li>
                {%- endfor -%}
              </ul>
            {%- endif -%}
          </div>
        </li>
      {%- endfor -%}
    </ul>
  </section>
{%- endif -%}

{%- if cv_sections.Volunteer and cv_sections.Volunteer.size > 0 -%}
  <section class="kp-section" id="volunteer">
    <div class="kp-section-head">
      <h2 class="kp-section-title">
        <span class="kp-section-icon"><i class="fa-solid fa-earth-europe" aria-hidden="true"></i></span>
        Volunteering &amp; International
      </h2>
    </div>

    <ul class="kp-timeline">
      {%- for item in cv_sections.Volunteer -%}
        <li class="kp-timeline-item">
          <span class="kp-timeline-dot" aria-hidden="true"></span>
          <div class="kp-timeline-card">
            <div class="kp-timeline-top">
              <div>
                <h3 class="kp-timeline-role">{{ item.position | escape }}</h3>
                <div class="kp-timeline-org">{{ item.company | escape }}</div>
              </div>
              <span class="kp-date-badge">
                {{ item.start_date }}{% if item.end_date %} &ndash; {{ item.end_date }}{% endif %}
              </span>
            </div>

            {%- if item.location -%}
              <div class="kp-meta">
                <span><i class="fa-solid fa-location-dot" aria-hidden="true"></i> {{ item.location | escape }}</span>
              </div>
            {%- endif -%}

            {%- if item.highlights and item.highlights.size > 0 -%}
              <ul class="kp-highlights">
                {%- for bullet in item.highlights -%}
                  <li>{{ bullet | escape }}</li>
                {%- endfor -%}
              </ul>
            {%- endif -%}
          </div>
        </li>
      {%- endfor -%}
    </ul>
  </section>
{%- endif -%}
