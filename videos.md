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

<div class="filter-bar" role="group" aria-label="Lọc theo loại video">
  <button type="button" class="btn btn-soft video-type-btn is-active" data-type="all">Tất cả</button>
  <button type="button" class="btn btn-soft video-type-btn" data-type="video">Video lẻ</button>
  <button type="button" class="btn btn-soft video-type-btn" data-type="playlist">Playlist</button>
</div>

<script>
  (function () {
    var btns = document.querySelectorAll(".video-type-btn");
    var targets = document.querySelectorAll("[data-filter-type]");
    if (!btns.length || !targets.length) return;

    btns.forEach(function (btn) {
      btn.addEventListener("click", function () {
        var type = btn.dataset.type;
        btns.forEach(function (b) { b.classList.toggle("is-active", b === btn); });
        targets.forEach(function (el) {
          el.hidden = !(type === "all" || el.dataset.filterType === type);
        });
      });
    });
  })();
</script>

{% if site.data.videos and site.data.videos.size > 0 %}
  {% assign first_vid = site.data.videos.first %}
  <div class="video-showcase" data-filter-type="video">
    <article class="card video-featured">
      <div class="video-embed">
        {% if vid.source == "drive" %}
          {% assign embed_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/preview" %}
          {% assign open_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/view" %}
          {% assign open_label = "Mở trên Google Drive ↗" %}
        {% else %}
          {% assign embed_url = "https://www.youtube-nocookie.com/embed/" | append: vid.id %}
          {% assign open_url = "https://www.youtube.com/watch?v=" | append: vid.id %}
          {% assign open_label = "Mở trên YouTube ↗" %}
        {% endif %}
        
        <div class="video-embed">
          <iframe
            src="{{ embed_url }}"
            title="{{ vid.title | escape }}"
            loading="lazy"
            allow="autoplay; fullscreen"
            allowfullscreen
          ></iframe>
        </div>
      </div>
      <div class="video-body">
        <span class="pill-badge">Nổi bật</span>
        <h2>{{ first_vid.title }}</h2>
        <p>{{ first_vid.description }}</p>
        <div class="video-actions">
          {% if vid.source == "drive" %}
            {% assign embed_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/preview" %}
            {% assign open_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/view" %}
            {% assign open_label = "Mở trên Google Drive ↗" %}
          {% else %}
            {% assign embed_url = "https://www.youtube-nocookie.com/embed/" | append: vid.id %}
            {% assign open_url = "https://www.youtube.com/watch?v=" | append: vid.id %}
            {% assign open_label = "Mở trên YouTube ↗" %}
          {% endif %}
          
          <div class="video-embed">
            <iframe
              src="{{ embed_url }}"
              title="{{ vid.title | escape }}"
              loading="lazy"
              allow="autoplay; fullscreen"
              allowfullscreen
            ></iframe>
          </div>
        </div>
      </div>
    </article>

    {% if site.data.videos.size > 1 %}
      <div class="video-grid">
        {% for vid in site.data.videos offset:1 %}
          <article class="card video-card">
            <div class="video-embed">
              {% if vid.source == "drive" %}
                {% assign embed_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/preview" %}
                {% assign open_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/view" %}
                {% assign open_label = "Mở trên Google Drive ↗" %}
              {% else %}
                {% assign embed_url = "https://www.youtube-nocookie.com/embed/" | append: vid.id %}
                {% assign open_url = "https://www.youtube.com/watch?v=" | append: vid.id %}
                {% assign open_label = "Mở trên YouTube ↗" %}
              {% endif %}
              
              <div class="video-embed">
                <iframe
                  src="{{ embed_url }}"
                  title="{{ vid.title | escape }}"
                  loading="lazy"
                  allow="autoplay; fullscreen"
                  allowfullscreen
                ></iframe>
              </div>
            </div>
            <div class="video-body">
              <h2>{{ vid.title }}</h2>
              <p>{{ vid.description }}</p>
              <div class="video-actions">
                {% if vid.source == "drive" %}
                  {% assign embed_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/preview" %}
                  {% assign open_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/view" %}
                  {% assign open_label = "Mở trên Google Drive ↗" %}
                {% else %}
                  {% assign embed_url = "https://www.youtube-nocookie.com/embed/" | append: vid.id %}
                  {% assign open_url = "https://www.youtube.com/watch?v=" | append: vid.id %}
                  {% assign open_label = "Mở trên YouTube ↗" %}
                {% endif %}
                
                <div class="video-embed">
                  <iframe
                    src="{{ embed_url }}"
                    title="{{ vid.title | escape }}"
                    loading="lazy"
                    allow="autoplay; fullscreen"
                    allowfullscreen
                  ></iframe>
                </div>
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

<section class="home-section" data-filter-type="playlist">
  <h2>Playlist Video</h2>
  {% if site.data.playlists and site.data.playlists.size > 0 %}
    {% for pl in site.data.playlists %}
      {% assign first_pl_vid = pl.videos.first %}
      <article class="card playlist-player" data-playlist="{{ pl.id }}">
        <div class="playlist-stage">
          <div class="video-embed">
            {% if vid.source == "drive" %}
              {% assign embed_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/preview" %}
              {% assign open_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/view" %}
              {% assign open_label = "Mở trên Google Drive ↗" %}
            {% else %}
              {% assign embed_url = "https://www.youtube-nocookie.com/embed/" | append: vid.id %}
              {% assign open_url = "https://www.youtube.com/watch?v=" | append: vid.id %}
              {% assign open_label = "Mở trên YouTube ↗" %}
            {% endif %}
            
            <div class="video-embed">
              <iframe
                src="{{ embed_url }}"
                title="{{ vid.title | escape }}"
                loading="lazy"
                allow="autoplay; fullscreen"
                allowfullscreen
              ></iframe>
            </div>
          </div>
          <div class="video-body">
            <span class="pill-badge">Playlist</span>
            <h3>{{ pl.title }}</h3>
            <p class="playlist-current-title muted">Đang chọn: {{ first_pl_vid.title }}</p>
            {% if pl.description %}<p>{{ pl.description }}</p>{% endif %}
          </div>
        </div>

        <ul class="playlist-items" aria-label="Danh sách video trong {{ pl.title | escape }}">
          {% for v in pl.videos %}
            <li>
              <button
                type="button"
                class="playlist-item-btn{% if forloop.first %} is-active{% endif %}"
                data-video-id="{{ v.id }}"
                data-video-title="{{ v.title | escape }}"
              >
                <span class="pl-index">{{ forloop.index }}</span>
                <span class="pl-title">{{ v.title }}</span>
              </button>
            </li>
          {% endfor %}
        </ul>
      </article>
    {% endfor %}
  {% else %}
    <p class="muted">Chưa có playlist nào trong <code>_data/playlists.yml</code>.</p>
  {% endif %}
</section>

<script>
  (function () {
    document.querySelectorAll(".playlist-player").forEach(function (box) {
      var iframe = box.querySelector(".playlist-iframe");
      var currentLabel = box.querySelector(".playlist-current-title");
      var buttons = box.querySelectorAll(".playlist-item-btn");
      if (!iframe || !buttons.length) return;

      buttons.forEach(function (btn) {
        btn.addEventListener("click", function () {
          var id = btn.dataset.videoId;
          var title = btn.dataset.videoTitle || "";
          iframe.src = "https://www.youtube-nocookie.com/embed/" + encodeURIComponent(id);
          iframe.title = title;
          if (currentLabel) currentLabel.textContent = "Đang chọn: " + title;
          buttons.forEach(function (b) {
            b.classList.toggle("is-active", b === btn);
          });
        });
      });
    });
  })();
</script>
