---
layout: default
title: "Shell Game at the 2026 Nature Conference: Autonomous Robotics"
description: "A robot that successfully plays the shell game regardless of tricks, shuffle speed, or shuffle length, showcased in a live demo at the 2026 Nature Conference."
image: /assets/images/projects/nature-conference-2026/shell-game.webp
permalink: /projects/nature-conference-2026/
project_id: nature-conference-2026
---

{% assign project = site.data.profile.projects | where: 'id', page.project_id | first %}
{% capture conference_link %}<a href="{{ project.conference.url | escape }}">{{ project.conference.name | escape }}</a>{% endcapture %}
<p>{{ project.description | escape | replace: project.conference.name, conference_link }}</p>

{% for video in project.videos %}
<section aria-labelledby="{{ video.id }}">
  <h2 id="{{ video.id }}">{{ video.title | escape }}</h2>
  <figure class="project-video">
    <video controls autoplay muted loop playsinline poster="{{ video.poster | relative_url }}" width="{{ video.width }}" height="{{ video.height }}" aria-label="{{ video.title | escape }}" aria-describedby="{{ video.id }}-caption">
      <source src="{{ video.src | relative_url }}" type="video/mp4">
      <a href="{{ video.src | relative_url }}">Download {{ video.title | escape }}</a>
    </video>
    <figcaption id="{{ video.id }}-caption">{{ video.caption | escape }}</figcaption>
  </figure>
</section>
{% endfor %}

{% if project.youtube %}
<section aria-labelledby="media-coverage">
  <h2 id="media-coverage">Media coverage</h2>
  <div class="project-video">
    <iframe src="{{ project.youtube.embed_url | escape }}" title="{{ project.youtube.title | escape }}" width="560" height="315" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <p class="project-video-link"><a href="{{ project.youtube.url | escape }}">Watch on YouTube</a></p>
</section>
{% endif %}

{% if project.photos %}
<section aria-labelledby="photos">
  <h2 id="photos">Photos</h2>
  <div class="project-gallery">
    {% for photo in project.photos %}
    <a class="project-photo" href="{{ photo.src | relative_url }}">
      <img src="{{ photo.src | relative_url }}" alt="{{ photo.alt | escape }}" width="{{ photo.width }}" height="{{ photo.height }}" loading="lazy">
    </a>
    {% endfor %}
  </div>
</section>
{% endif %}

<p class="project-back"><a href="{{ '/' | relative_url }}#projects">Back to Projects</a></p>
