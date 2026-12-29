---
layout: default
title: Portfolio
description: Giới thiệu tác giả, kỹ năng và các sản phẩm tiêu biểu của Martinsite theo nhóm.
back_url: /
back_label: Trang chủ
---

{% assign pf = site.data.portfolio %}

<section class="card portfolio-intro">
  <span class="pill-badge">Portfolio</span>
  <h1>{{ pf.profile.name | default: "Martinsite" }}</h1>
  <p class="hero-lead">{{ pf.profile.tagline }}</p>
  {% if pf.profile.skills and pf.profile.skills.size > 0 %}
    <div class="tag-row">
      {% for skill in pf.profile.skills %}
        <span class="pill-badge">{{ skill }}</span>
      {% endfor %}
    </div>
  {% endif %}
</section>

<section class="home-section">
  <div class="filter-bar" role="group" aria-label="Lọc portfolio theo loại">
    <button type="button" class="btn btn-soft filter-btn is-active" data-filter="all">Tất cả</button>
    <button type="button" class="btn btn-soft filter-btn" data-filter="website">Website</button>
    <button type="button" class="btn btn-soft filter-btn" data-filter="game">Game</button>
    <button type="button" class="btn btn-soft filter-btn" data-filter="ung-dung">Ứng dụng</button>
    <button type="button" class="btn btn-soft filter-btn" data-filter="sang-tao">Sáng tạo nội dung</button>
  </div>

  <div class="portfolio-grid">
    {% for item in pf.items %}
      <article class="card portfolio-card" data-category="{{ item.category }}">
        {% if item.image != "" %}
          <img
            class="post-thumb"
            src="{{ item.image | relative_url }}"
            alt="{{ item.title }}"
            loading="lazy"
          >
        {% endif %}
        <span class="pill-badge">{{ item.category }}</span>
        <h2>{{ item.title }}</h2>
        {% if item.role %}
          <p class="meta-date">Vai trò: {{ item.role }}</p>
        {% endif %}
        <p>{{ item.summary }}</p>
        {% if item.url and item.url != "" %}
          {% if item.external %}
            <a class="btn btn-soft" href="{{ item.url }}" target="_blank" rel="noopener noreferrer">Xem chi tiết ↗</a>
          {% else %}
            <a class="btn btn-soft" href="{{ item.url | relative_url }}">Xem chi tiết</a>
          {% endif %}
        {% endif %}
      </article>
    {% endfor %}
  </div>
</section>

<script>
  (function () {
    var buttons = document.querySelectorAll(".filter-btn");
    var cards = document.querySelectorAll(".portfolio-card");
    if (!buttons.length || !cards.length) return;

    buttons.forEach(function (btn) {
      btn.addEventListener("click", function () {
        var filter = btn.dataset.filter;
        buttons.forEach(function (b) {
          b.classList.toggle("is-active", b === btn);
        });
        cards.forEach(function (card) {
          var show = filter === "all" || card.dataset.category === filter;
          card.hidden = !show;
        });
      });
    });
  })();
</script>
