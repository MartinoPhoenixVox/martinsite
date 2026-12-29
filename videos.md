---
layout: default
title: Video
description: Danh sách video YouTube được tuyển chọn trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Video</h1>
  <p class="muted">Danh sách video YouTube được chọn (không tự phát khi mở trang).</p>
</section>

<div class="video-grid">
  {% for vid in site.data.videos %}
    <article class="card video-card">
      <div class="video-embed">
        <iframe
          src="https://www.youtube-nocookie.com/embed/{{ vid.id }}"
          title="{{ vid.title | escape }}"
          loading="lazy"
          allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen
        ></iframe>
      </div>

      <div class="video-body">
        <h2>{{ vid.title }}</h2>
        <p>{{ vid.description }}</p>
        <div class="video-actions">
          <a
            class="btn btn-soft"
            href="https://www.youtube.com/watch?v={{ vid.id }}"
            target="_blank"
            rel="noopener noreferrer"
          >
            Mở trên YouTube ↗
          </a>
        </div>
      </div>
    </article>
  {% endfor %}
</div>
