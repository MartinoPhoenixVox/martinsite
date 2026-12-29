---
layout: default
title: Sách
description: Danh sách sách và tiểu thuyết dài kỳ trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Sách / Tiểu thuyết</h1>
  <p class="muted">Chọn một tác phẩm để xem giới thiệu và mục lục chương.</p>
</section>

<div class="filter-bar" role="group" aria-label="Lọc theo trạng thái">
  <button type="button" class="btn btn-soft shelf-btn is-active" data-status="all">Tất cả</button>
  <button type="button" class="btn btn-soft shelf-btn" data-status="Đang cập nhật">Đang cập nhật</button>
  <button type="button" class="btn btn-soft shelf-btn" data-status="Đang thực hiện">Đang thực hiện</button>
  <button type="button" class="btn btn-soft shelf-btn" data-status="Hoàn thành">Hoàn thành</button>
</div>

{% if site.books.size > 0 %}
  <div class="book-grid">
    {% for book in site.books %}
      <article class="card book-card" data-status="{{ book.status | default: '' | escape }}">
        {% if book.cover %}
          <a href="{{ book.url | relative_url }}">
            <img
              class="book-cover"
              src="{{ book.cover | relative_url }}"
              alt="Bìa {{ book.title }}"
              loading="lazy"
            >
          </a>
        {% endif %}
        <div class="book-body">
          {% if book.status %}
            <span class="pill-badge">{{ book.status }}</span>
          {% endif %}
          <h2><a href="{{ book.url | relative_url }}">{{ book.title }}</a></h2>
          <p>{{ book.description }}</p>
        </div>
      </article>
    {% endfor %}
  </div>
{% else %}
  <div class="card">
    <p class="muted">Chưa có tác phẩm nào trong thư mục <code>_books/</code>.</p>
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
