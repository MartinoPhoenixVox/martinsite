---
layout: default
title: Video
description: Danh sách video và playlist YouTube được tuyển chọn trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Video</h1>
  <p class="muted">Danh sách video và playlist được chọn (không tự phát khi mở trang).</p>
</section>

<div class="filter-bar" role="group" aria-label="Lọc theo loại video">
  <button type="button" class="btn btn-soft video-type-btn is-active" data-type="all">Tất cả</button>
  <button type="button" class="btn btn-soft video-type-btn" data-type="video">Video lẻ</button>
  <button type="button" class="btn btn-soft video-type-btn" data-type="playlist">Playlist</button>
</div>

<div data-filter-type="video">
  {% if site.data.videos and site.data.videos.size > 0 %}
    {% assign first_vid = site.data.videos.first %}
    {% if first_vid.source == "drive" %}
      {% assign first_embed = "https://drive.google.com/file/d/" | append: first_vid.id | append: "/preview" %}
      {% assign first_open = "https://drive.google.com/file/d/" | append: first_vid.id | append: "/view" %}
      {% assign first_label = "Mở trên Google Drive ↗" %}
    {% else %}
      {% assign first_embed = "https://www.youtube-nocookie.com/embed/" | append: first_vid.id %}
      {% assign first_open = "https://www.youtube.com/watch?v=" | append: first_vid.id %}
      {% assign first_label = "Mở trên YouTube ↗" %}
    {% endif %}

    <div class="video-showcase">
      <article class="card video-featured">
        <div class="video-embed">
          <iframe
            src="{{ first_embed }}"
            title="{{ first_vid.title | escape }}"
            loading="lazy"
            allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            allowfullscreen
          ></iframe>
        </div>
        <div class="video-body">
          <span class="pill-badge">Nổi bật</span>
          <h2>{{ first_vid.title }}</h2>
          <p>{{ first_vid.description }}</p>
          <div class="video-actions">
            <a class="btn btn-soft" href="{{ first_open }}" target="_blank" rel="noopener noreferrer">
              {{ first_label }}
            </a>
          </div>
        </div>
      </article>

      {% if site.data.videos.size > 1 %}
        <div class="video-grid">
          {% for vid in site.data.videos offset:1 %}
            {% if vid.source == "drive" %}
              {% assign embed_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/preview" %}
              {% assign open_url = "https://drive.google.com/file/d/" | append: vid.id | append: "/view" %}
              {% assign open_label = "Mở trên Google Drive ↗" %}
            {% else %}
              {% assign embed_url = "https://www.youtube-nocookie.com/embed/" | append: vid.id %}
              {% assign open_url = "https://www.youtube.com/watch?v=" | append: vid.id %}
              {% assign open_label = "Mở trên YouTube ↗" %}
            {% endif %}

            <article class="card video-card">
              <div class="video-embed">
                <iframe
                  src="{{ embed_url }}"
                  title="{{ vid.title | escape }}"
                  loading="lazy"
                  allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                  allowfullscreen
                ></iframe>
              </div>
              <div class="video-body">
                <h2>{{ vid.title }}</h2>
                <p>{{ vid.description }}</p>
                <div class="video-actions">
                  <a class="btn btn-soft" href="{{ open_url }}" target="_blank" rel="noopener noreferrer">
                    {{ open_label }}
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
</div>

<section class="home-section" data-filter-type="playlist">
  <h2>Playlist Video</h2>
  {% if site.data.playlists and site.data.playlists.size > 0 %}
    {% for pl in site.data.playlists %}
      {% assign first_pl_vid = pl.videos.first %}
      {% if first_pl_vid.source == "drive" %}
        {% assign first_pl_src = "https://drive.google.com/file/d/" | append: first_pl_vid.id | append: "/preview" %}
      {% else %}
        {% assign first_pl_src = "https://www.youtube-nocookie.com/embed/" | append: first_pl_vid.id %}
      {% endif %}

      <article class="card playlist-player" data-playlist="{{ pl.id }}">
        <div class="playlist-stage">
          <div class="video-embed">
            <iframe
              class="playlist-iframe"
              src="{{ first_pl_src }}"
              title="{{ first_pl_vid.title | default: pl.title | escape }}"
              loading="lazy"
              allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              allowfullscreen
            ></iframe>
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
            {% if v.source == "drive" %}
              {% assign v_src = "https://drive.google.com/file/d/" | append: v.id | append: "/preview" %}
            {% else %}
              {% assign v_src = "https://www.youtube-nocookie.com/embed/" | append: v.id %}
            {% endif %}
            <li>
              <button
                type="button"
                class="playlist-item-btn{% if forloop.first %} is-active{% endif %}"
                data-video-src="{{ v_src | escape }}"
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
    function initVideosPage() {
      // 1. Lọc Tất cả / Video lẻ / Playlist
      var filterBtns = Array.prototype.slice.call(document.querySelectorAll(".video-type-btn"));
      var targets = Array.prototype.slice.call(document.querySelectorAll("[data-filter-type]"));

      filterBtns.forEach(function (btn) {
        btn.addEventListener("click", function () {
          var type = btn.getAttribute("data-type") || "all";
          filterBtns.forEach(function (b) {
            b.classList.toggle("is-active", b === btn);
          });
          targets.forEach(function (el) {
            var elType = el.getAttribute("data-filter-type");
            el.hidden = !(type === "all" || elType === type);
          });
        });
      });

      // 2. Chuyển tập trong Playlist
      var players = Array.prototype.slice.call(document.querySelectorAll(".playlist-player"));
      players.forEach(function (box) {
        var iframe = box.querySelector(".playlist-iframe");
        var currentLabel = box.querySelector(".playlist-current-title");
        var buttons = Array.prototype.slice.call(box.querySelectorAll(".playlist-item-btn"));
        if (!iframe || !buttons.length) return;

        buttons.forEach(function (btn) {
          btn.addEventListener("click", function (e) {
            e.preventDefault();
            var src = (btn.getAttribute("data-video-src") || "").trim();
            var title = btn.getAttribute("data-video-title") || "";
            if (!src) return;

            iframe.removeAttribute("loading");
            iframe.setAttribute("src", src);
            iframe.setAttribute("title", title);

            if (currentLabel) {
              currentLabel.textContent = "Đang chọn: " + title;
            }
            buttons.forEach(function (b) {
              b.classList.toggle("is-active", b === btn);
            });
          });
        });
      });
    }

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", initVideosPage);
    } else {
      initVideosPage();
    }
  })();
</script>
