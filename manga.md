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

<div class="filter-bar" role="group" aria-label="Lọc theo trạng thái">
  <button type="button" class="btn btn-soft shelf-btn is-active" data-status="all">Tất cả</button>
  <button type="button" class="btn btn-soft shelf-btn" data-status="Đang cập nhật">Đang cập nhật</button>
  <button type="button" class="btn btn-soft shelf-btn" data-status="Đang thực hiện">Đang thực hiện</button>
  <button type="button" class="btn btn-soft shelf-btn" data-status="Hoàn thành">Hoàn thành</button>
</div>

{% if site.manga.size > 0 %}
  <div class="book-grid">
    {% for item in site.manga %}
      <article class="card book-card" data-status="{{ item.status | default: '' | escape }}">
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

<script>
  (function () {
    var btns = document.querySelectorAll(".shelf-btn");
    var cards = document.querySelectorAll(".book-card");
    if (!btns.length || !cards.length) return;

    btns.forEach(function (btn) {
      btn.addEventListener("click", function () {
        var status = btn.dataset.status;
        btns.forEach(function (b) { b.classList.toggle("is-active", b === btn); });
        cards.forEach(function (card) {
          card.hidden = !(status === "all" || card.dataset.status === status);
        });
      });
    });
  })();
</script>
