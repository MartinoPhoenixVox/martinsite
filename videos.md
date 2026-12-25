---
layout: default
title: Video
description: Danh sách video YouTube được tuyển chọn trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Video</h1>
  <p class="muted">Mặc định không tự phát. Bạn có thể mở trên YouTube hoặc bấm xem trực tiếp.</p>
</section>

<div class="video-grid">
  {% for vid in site.data.videos %}
    <article class="card video-card">
      <div class="video-stage" data-video-id="{{ vid.id }}" data-video-title="{{ vid.title | escape }}">
        <a
          class="video-poster-link"
          href="https://www.youtube.com/watch?v={{ vid.id }}"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="{{ vid.thumbnail | default: 'https://img.youtube.com/vi/' | append: vid.id | append: '/hqdefault.jpg' }}"
            alt="Ảnh thu nhỏ: {{ vid.title }}"
            loading="lazy"
          >
        </a>
      </div>

      <div class="video-body">
        <h2>{{ vid.title }}</h2>
        <p>{{ vid.description }}</p>
        <div class="video-actions">
          <button type="button" class="btn btn-play-embed">Xem trực tiếp</button>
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

<script>
  (function () {
    document.querySelectorAll(".btn-play-embed").forEach(function (btn) {
      btn.addEventListener("click", function () {
        var card = btn.closest(".video-card");
        var stage = card && card.querySelector(".video-stage");
        if (!stage || stage.dataset.loaded === "1") return;

        var id = stage.dataset.videoId;
        var title = stage.dataset.videoTitle || "YouTube video";
        var wrap = document.createElement("div");
        wrap.className = "video-embed";

        var iframe = document.createElement("iframe");
        iframe.src = "https://www.youtube-nocookie.com/embed/" + encodeURIComponent(id) + "?autoplay=0";
        iframe.title = title;
        iframe.loading = "lazy";
        iframe.allow = "accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share";
        iframe.allowFullscreen = true;

        wrap.appendChild(iframe);
        stage.innerHTML = "";
        stage.appendChild(wrap);
        stage.dataset.loaded = "1";
        btn.disabled = true;
        btn.textContent = "Đang nhúng";
      });
    });
  })();
</script>
