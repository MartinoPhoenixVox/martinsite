---
layout: default
title: Dự án
description: Danh sách dự án phần mềm và dự án game kèm trạng thái, công nghệ và liên kết.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Dự án &amp; Game</h1>
  <p class="muted">Lọc theo trạng thái cập nhật trên repository.</p>
</section>

<div class="filter-bar" role="group" aria-label="Lọc dự án theo trạng thái">
  <button type="button" class="btn btn-soft status-btn is-active" data-status="all">Tất cả</button>
  <button type="button" class="btn btn-soft status-btn" data-status="Đang thực hiện">Đang thực hiện</button>
  <button type="button" class="btn btn-soft status-btn" data-status="Đã hoàn thành">Đã hoàn thành</button>
  <button type="button" class="btn btn-soft status-btn" data-status="Tạm dừng">Tạm dừng</button>
</div>

{% if site.projects.size > 0 %}
  <div class="project-grid">
    {% for proj in site.projects %}
      <article class="card project-card" data-status="{{ proj.status | default: 'Đang thực hiện' }}">
        {% if proj.cover %}
          <a href="{{ proj.url | relative_url }}">
            <img
              class="post-thumb"
              src="{{ proj.cover | relative_url }}"
              alt="{{ proj.title }}"
              loading="lazy"
            >
          </a>
        {% endif %}
        <span class="pill-badge">{{ proj.status | default: "Đang thực hiện" }}</span>
        <h2><a href="{{ proj.url | relative_url }}">{{ proj.title }}</a></h2>
        <p>{{ proj.description }}</p>
        {% if proj.tech and proj.tech.size > 0 %}
          <div class="tag-row">
            {% for t in proj.tech %}
              <span class="pill-badge">{{ t }}</span>
            {% endfor %}
          </div>
        {% endif %}
      </article>
    {% endfor %}
  </div>
{% else %}
  <div class="card">
    <p class="muted">Chưa có dự án nào trong thư mục <code>_projects/</code>.</p>
  </div>
{% endif %}

<script>
  (function () {
    var buttons = document.querySelectorAll(".status-btn");
    var cards = document.querySelectorAll(".project-card");
    if (!buttons.length || !cards.length) return;

    buttons.forEach(function (btn) {
      btn.addEventListener("click", function () {
        var status = btn.dataset.status;
        buttons.forEach(function (b) {
          b.classList.toggle("is-active", b === btn);
        });
        cards.forEach(function (card) {
          var show = status === "all" || card.dataset.status === status;
          card.hidden = !show;
        });
      });
    });
  })();
</script>
