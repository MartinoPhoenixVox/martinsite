---
layout: default
title: Manga
description: Danh sách manga và dự án truyện tranh trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Manga</h1>
  <p class="muted">Chọn một tác phẩm để xem giới thiệu và danh sách chương.</p>
</section>

{% if site.manga.size > 0 %}
  <div class="book-grid">
    {% for item in site.manga %}
      <article class="card book-card">
        {% if item.cover %}
          <a href="{{ item.url | relative_url }}">
            <img
              class="book-cover"
              src="{{ item.cover | relative_url }}"
              alt="Bìa {{ item.title }}"
              loading="lazy"
            >
          </a>
        {% endif %}
        <div class="book-body">
          {% if item.status %}
            <span class="pill-badge">{{ item.status }}</span>
          {% endif %}
          <h2><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h2>
          <p>{{ item.description }}</p>
        </div>
      </article>
    {% endfor %}
  </div>
{% else %}
  <div class="card">
    <p class="muted">Chưa có manga nào trong thư mục <code>_manga/</code>.</p>
  </div>
{% endif %}
