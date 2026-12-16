---
layout: default
title: Index
permalink: /
---

<div class="editorial-index">
  <!-- Left Column, Row 1: Profile Intro & Editorial Shortcuts -->
  <section class="site-intro" aria-label="Introduction">
    <div class="intro-identity">
      <img
        src="{{ '/assets/img/prof_pic.png' | relative_url }}"
        alt="{{ site.first_name }} {{ site.last_name }}"
        class="intro-portrait"
        loading="eager"
      >
      <div class="intro-headings">
        <span class="intro-name">{{ site.first_name }} {{ site.last_name }}.</span>
        <span class="intro-role">Last-Year Master&rsquo;s Student &middot; Data Science</span>
        <span class="intro-location">Lille, France</span>
      </div>
    </div>

    <hr class="ed-rule">

    <p class="intro-bio">
      Pursuing a dual degree in <strong>Engineering</strong> and <strong>Data Science</strong> at
      <strong>&Eacute;cole Centrale de Lille</strong> and <strong>Universit&eacute; de Lille</strong>,
      with an exchange semester at <strong>Doshisha University</strong> (Kyoto) and Data Science
      experience at <strong>D&eacute;cathlon Digital</strong>.
    </p>

    <p class="intro-availability">
      Looking for a <strong>6-month Data Scientist internship starting in March</strong>, with a
      strong focus on applied research and innovation.
    </p>

    <nav class="index-nav" aria-label="Section shortcuts">
      <ul class="link-ul">
        <li><a href="{{ '/projects/' | relative_url }}">Research &amp; Projects</a></li>
        <li><a href="{{ '/#experience' | relative_url }}">Experience</a></li>
        <li><a href="{{ '/cv/' | relative_url }}">Curriculum Vitae</a></li>
        <li><a href="{{ '/resources/' | relative_url }}">Resources &amp; Card</a></li>
        {%- if site.data.socials.linkedin_username -%}
          <li><a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" target="_blank" rel="noopener noreferrer">LinkedIn</a></li>
        {%- endif -%}
        {%- if site.data.socials.github_username -%}
          <li><a href="https://github.com/{{ site.data.socials.github_username }}" target="_blank" rel="noopener noreferrer">GitHub</a></li>
        {%- endif -%}
        {%- if site.data.socials.email -%}
          <li><a href="mailto:{{ site.data.socials.email }}">Email</a></li>
        {%- endif -%}
      </ul>
    </nav>
  </section>

  <!-- Right Column (Spans Rows 1–2): Research & Projects -->
  <section class="section-col" aria-labelledby="research-heading">
    <h1 class="tag-block-heading" id="research-heading">Research &amp; Projects</h1>

    <div class="post-list">
      {%- assign sorted_projects = site.projects | sort: "importance" -%}
      {%- if sorted_projects.size > 0 -%}
        {%- for project in sorted_projects limit: 5 -%}
          <article class="post-box">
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
                  <a class="tag" data-tag="{{ tag | slugify }}" href="{{ '/projects/' | relative_url }}?tag={{ tag | slugify }}">{{ tag | escape }}</a>
                {%- endfor -%}
              </div>
            {%- endif -%}
          </article>
        {%- endfor -%}
      {%- else -%}
        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/projects/#decentralized-bandits' | relative_url }}">Collaborative Learning Without Orchestration: Customized and Decentralized Bandits</a>
          </h2>
          <div class="post-date">2025&ndash;2026 &middot; Research Project &middot; Master Data Science, Universit&eacute; de Lille</div>
          <p>
            Research study on decentralized multi-armed bandit algorithms enabling customized
            collaborative learning across agents without a central orchestrator.
          </p>
          <div class="post-meta-row">
            <span class="status-note">Full write-up in preparation</span>
          </div>
          <div class="taglist">
            <span class="tag-label">Tags:</span>
            <a class="tag" href="{{ '/projects/?tag=bandits' | relative_url }}">bandits</a>
            <a class="tag" href="{{ '/projects/?tag=reinforcement-learning' | relative_url }}">reinforcement-learning</a>
            <a class="tag" href="{{ '/projects/?tag=research' | relative_url }}">research</a>
          </div>
        </article>

        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/projects/#biodiversity-vision' | relative_url }}">Image Analysis for Biodiversity Inventorying</a>
          </h2>
          <div class="post-date">2025&ndash;2026 &middot; Research Project &middot; Master Data Science, Universit&eacute; de Lille</div>
          <p>
            Research study applying computer vision and image analysis techniques to support
            automated biodiversity inventorying as part of the Centrale Lille &amp; Universit&eacute; de Lille
            Master Data Science double degree.
          </p>
          <div class="post-meta-row">
            <span class="status-note">Full write-up in preparation</span>
          </div>
          <div class="taglist">
            <span class="tag-label">Tags:</span>
            <a class="tag" href="{{ '/projects/?tag=computer-vision' | relative_url }}">computer-vision</a>
            <a class="tag" href="{{ '/projects/?tag=research' | relative_url }}">research</a>
            <a class="tag" href="{{ '/projects/?tag=data-science' | relative_url }}">data-science</a>
          </div>
        </article>

        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/projects/#nikkei-forecasting' | relative_url }}">Stock Price Forecasting on the Nikkei 225 Index</a>
          </h2>
          <div class="post-date">2025 &middot; Exchange Semester &middot; Doshisha University, Kyoto</div>
          <p>
            Financial time-series forecasting on the Nikkei 225 index combining
            <span class="small-caps">lstm</span> neural architectures with
            <span class="small-caps">llm</span>-based signals during coursework in
            Advanced Statistical Finance and Pattern Recognition.
          </p>
          <div class="post-meta-row">
            <span class="status-note">Full write-up in preparation</span>
          </div>
          <div class="taglist">
            <span class="tag-label">Tags:</span>
            <a class="tag" href="{{ '/projects/?tag=time-series' | relative_url }}">time-series</a>
            <a class="tag" href="{{ '/projects/?tag=deep-learning' | relative_url }}">deep-learning</a>
            <a class="tag" href="{{ '/projects/?tag=llm' | relative_url }}">llm</a>
          </div>
        </article>

        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/projects/#cnn-logo-detection' | relative_url }}">Logo Detection on Images using <span class="small-caps">cnn</span> Models</a>
          </h2>
          <div class="post-date">2025 &middot; Exchange Semester &middot; Doshisha University, Kyoto</div>
          <p>
            Visual object and brand-logo detection pipeline built with convolutional neural
            networks (<span class="small-caps">cnn</span>) for pattern recognition on real-world imagery.
          </p>
          <div class="post-meta-row">
            <span class="status-note">Full write-up in preparation</span>
          </div>
          <div class="taglist">
            <span class="tag-label">Tags:</span>
            <a class="tag" href="{{ '/projects/?tag=computer-vision' | relative_url }}">computer-vision</a>
            <a class="tag" href="{{ '/projects/?tag=deep-learning' | relative_url }}">deep-learning</a>
          </div>
        </article>

        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/projects/#solar-foundry' | relative_url }}">Fresnel-Lens Solar Foundry</a>
          </h2>
          <div class="post-date">Since 2022 &middot; Engineering Team Project &middot; &Eacute;cole Centrale de Lille</div>
          <p>
            Collaborative mechanical and optical engineering project to design, prototype,
            and assemble a solar foundry concentrating thermal energy with three Fresnel lenses.
          </p>
          <div class="post-meta-row">
            <span class="status-note">Full write-up in preparation</span>
          </div>
          <div class="taglist">
            <span class="tag-label">Tags:</span>
            <a class="tag" href="{{ '/projects/?tag=engineering' | relative_url }}">engineering</a>
            <a class="tag" href="{{ '/projects/?tag=hardware' | relative_url }}">hardware</a>
          </div>
        </article>
      {%- endif -%}
    </div>

    <div class="archive-link-wrap">
      <a class="archive-link" href="{{ '/projects/' | relative_url }}">All Research &amp; Projects &rarr;</a>
    </div>
  </section>

  <!-- Left Column, Row 2: Experience, Education & Technical Stack -->
  <section class="notes-col" id="experience" aria-labelledby="experience-heading">
    <h1 class="tag-block-heading" id="experience-heading">Experience</h1>

    {%- assign cv_sections = site.data.cv.cv.sections -%}
    <div class="post-list">
      {%- for item in cv_sections.Experience -%}
        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/cv/#experience' | relative_url }}">{{ item.position | escape }} &mdash; {{ item.company | escape }}</a>
          </h2>
          <div class="post-date">
            {%- if item.start_date == item.end_date -%}
              {{ item.start_date }}
            {%- else -%}
              {{ item.start_date }}{% if item.end_date %} &ndash; {{ item.end_date }}{% endif %}
            {%- endif -%}
            {%- if item.location %} &middot; {{ item.location | escape }}{% endif -%}
          </div>
          {%- if item.highlights and item.highlights.size > 0 -%}
            <ul class="ed-exp-list">
              {%- for bullet in item.highlights -%}
                <li>{{ bullet | escape }}</li>
              {%- endfor -%}
            </ul>
          {%- endif -%}
        </article>
      {%- endfor -%}

      {%- for item in cv_sections.Volunteer -%}
        <article class="post-box">
          <h2 class="post-title">
            <a href="{{ '/cv/#volunteer' | relative_url }}">{{ item.position | escape }} &mdash; <span class="small-caps">wwoof</span></a>
          </h2>
          <div class="post-date">
            {{ item.start_date }}{% if item.end_date %} &ndash; {{ item.end_date }}{% endif %}{% if item.location %} &middot; {{ item.location | escape }}{% endif %}
          </div>
          {%- if item.highlights and item.highlights.size > 0 -%}
            <p>{{ item.highlights | join: " " | escape }}</p>
          {%- endif -%}
        </article>
      {%- endfor -%}
    </div>

    <h1 class="tag-block-heading ed-sub-heading" id="education">Education</h1>
    <div class="post-list">
      {%- for item in cv_sections.Education limit: 3 -%}
        <article class="post-box post-box-compact">
          <h2 class="post-title">
            <a href="{{ '/cv/#education' | relative_url }}">{{ item.studyType | escape }} &mdash; {{ item.institution | escape }}</a>
          </h2>
          <div class="post-date">
            {{ item.start_date }}{% if item.end_date %} &ndash; {{ item.end_date }}{% endif %}{% if item.location %} &middot; {{ item.location | escape }}{% endif %}
          </div>
        </article>
      {%- endfor -%}
    </div>

    <h1 class="tag-block-heading ed-sub-heading" id="skills">Tools &amp; Languages</h1>
    <dl class="ed-meta-list">
      {%- for skill in cv_sections.Skills limit: 2 -%}
        <dt>{{ skill.name | escape }}</dt>
        <dd>{{ skill.keywords | escape }}</dd>
      {%- endfor -%}
      {%- if cv_sections.Languages and cv_sections.Languages.size > 0 -%}
        <dt>Languages</dt>
        <dd>
          {%- for lang in cv_sections.Languages -%}
            {{ lang.name | escape }} ({{ lang.summary | escape }}){% unless forloop.last %} &middot; {% endunless %}
          {%- endfor -%}
        </dd>
      {%- endif -%}
    </dl>

    <div class="archive-link-wrap">
      <a class="archive-link" href="{{ '/cv/' | relative_url }}">Full Curriculum Vitae &rarr;</a>
    </div>
  </section>
</div>
