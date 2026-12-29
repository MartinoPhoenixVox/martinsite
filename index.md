---
layout: default
title: Trang chủ
description: Giới thiệu Martinsite — blog, video, khu vực đọc sách/tiểu thuyết và manga, portfolio cùng các dự án cá nhân.
---

<section class="hero card hero-with-logo">
  <img
    class="hero-logo"
    src="{{ '/assets/img/logo-martinsite.webp' | relative_url }}"
    alt="Logo Martinsite"
    width="120"
    height="120"
  >
  <div class="hero-content">
    <span class="pill-badge">✿ Pastel Sakura · Martinsite</span>
    <h1 class="hero-title">{{ site.title | default: "Martinsite" }}</h1>
    <p class="hero-lead">
      Không gian cá nhân lưu trữ bài viết, video tuyển chọn, truyện chữ/sách, manga, portfolio và các dự án phần mềm/game.
    </p>
    <div class="hero-actions">
      <a class="btn" href="{{ '/portfolio/' | relative_url }}">Xem Portfolio</a>
      <a class="btn btn-soft" href="{{ '/projects/' | relative_url }}">Khám phá Dự án</a>
    </div>
  </div>
</section>

<section class="home-section">
  <h2>Khu vực chính</h2>
  <div class="hub-grid">
    <a class="card hub-card" href="{{ '/blog/' | relative_url }}">
      <strong>Bài viết</strong>
      <span>Nhật ký, ghi chú kỹ thuật và góc nhìn cá nhân.</span>
    </a>
    <a class="card hub-card" href="{{ '/videos/' | relative_url }}">
      <strong>Video</strong>
      <span>Danh sách video/playlist YouTube được chọn.</span>
    </a>
    <a class="card hub-card" href="{{ '/books/' | relative_url }}">
      <strong>Sách / Tiểu thuyết</strong>
      <span>Tác phẩm dài kỳ, mục lục và trình đọc từng chương.</span>
    </a>
    <a class="card hub-card" href="{{ '/manga/' | relative_url }}">
      <strong>Manga</strong>
      <span>Truyện tranh chia chương, tối ưu đọc trên điện thoại.</span>
    </a>
    <a class="card hub-card" href="{{ '/portfolio/' | relative_url }}">
      <strong>Portfolio</strong>
      <span>Kỹ năng, vai trò và sản phẩm tiêu biểu theo nhóm.</span>
    </a>
    <a class="card hub-card" href="{{ '/projects/' | relative_url }}">
      <strong>Dự án</strong>
      <span>Dự án phần mềm &amp; game kèm trạng thái, repo và demo.</span>
    </a>
  </div>
</section>

<section class="home-section latest-grid">
  <div class="card">
    <h2>Bài viết mới nhất</h2>
    {% if site.posts.size > 0 %}
      <ul class="clean-list">
        {% for post in site.posts limit: 3 %}
          <li>
            <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            <small class="meta-date">{{ post.date | date: "%d/%m/%Y" }}</small>
          </li>
        {% endfor %}
      </ul>
    {% else %}
      <p class="muted">Chưa có bài viết nào. Sẽ cập nhật ở Bài 6.</p>
    {% endif %}
  </div>

  <div class="card">
    <h2>Dự án cập nhật</h2>
    {% if site.projects.size > 0 %}
      <ul class="clean-list">
        {% for proj in site.projects limit: 3 %}
          <li>
            <a href="{{ proj.url | relative_url }}">{{ proj.title }}</a>
            {% if proj.status %}
              <span class="pill-badge">{{ proj.status }}</span>
            {% endif %}
          </li>
        {% endfor %}
      </ul>
    {% else %}
      <p class="muted">Chưa có dự án nào. Sẽ cập nhật ở Bài 9.</p>
    {% endif %}
  </div>
</section>
