---
layout: default
title: Video
description: Danh sách video và playlist YouTube được tuyển chọn trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Video</h1>
  <p class="muted">Danh sách video và playlist YouTube được chọn (không tự phát khi mở trang).</p>
</section>

{% if site.data.videos and site.data.videos.size > 0 %}
  {% assign first_vid = site.data.videos.first %}
  <div class="video-showcase">
    <article class="card video-featured">
      <div class="video-embed">
        <iframe
          src="https://www.youtube-nocookie.com/embed/{{ first_vid.id }}"
          title="{{ first_vid.title | escape }}"
          loading="lazy"
          allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen
        ></iframe>
      </div>
      <div class="video-body">
        <span class="pill-badge">Nổi bật</span>
        <h2>{{ first_vid.title }}</h2>
        <p>{{ first_vid.description }}</p>
        <div class="video-actions">
          <a
            class="btn btn-soft"
            href="https://www.youtube.com/watch?v={{ first_vid.id }}"
            target="_blank"
            rel="noopener noreferrer"
          >
            Mở trên YouTube ↗
          </a>
        </div>
      </div>
    </article>

    {% if site.data.videos.size > 1 %}
      <div class="video-grid">
        {% for vid in site.data.videos offset:1 %}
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
    {% endif %}
  </div>
{% else %}
  <div class="card">
    <p class="muted">Chưa có video nào trong <code>_data/videos.yml</code>.</p>
  </div>
{% endif %}

<!-- BẮT ĐẦU KHỐI PLAYLIST (đặt tách biệt sau khối video lẻ) -->
<section class="home-section">
  <h2>Playlist YouTube</h2>
  {% if site.data.playlists and site.data.playlists.size > 0 %}
    <div class="video-grid">
      {% for pl in site.data.playlists %}
        <article class="card video-card" data-type="playlist" data-category="{{ pl.category | default: 'chung' }}">
          <div class="video-embed">
            <iframe
              src="https://www.youtube-nocookie.com/embed/videoseries?list={{ pl.id }}"
              title="{{ pl.title | escape }}"
              loading="lazy"
              allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              allowfullscreen
            ></iframe>
          </div>
          <div class="video-body">
            <span class="pill-badge">Playlist</span>
            <h3>{{ pl.title }}</h3>
            <p>{{ pl.description }}</p>
            <div class="video-actions">
              <a
                class="btn btn-soft"
                href="https://www.youtube.com/playlist?list={{ pl.id }}"
                target="_blank"
                rel="noopener noreferrer"
              >
                Mở Playlist trên YouTube ↗
              </a>
            </div>
          </div>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <p class="muted">Chưa có playlist nào trong <code>_data/playlists.yml</code>.</p>
  {% endif %}
</section>
