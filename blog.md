---
layout: default
title: Bài viết
description: Danh sách bài viết, ghi chú kỹ thuật và nhật ký cá nhân trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Bài viết</h1>
  <p class="muted">Sắp xếp theo thứ tự mới nhất. Có thể lọc theo danh mục hoặc từ khóa.</p>
</section>

{% if site.posts.size > 0 %}
  {% assign all_cats = "" | split: "" %}
  {% for post in site.posts %}
    {% for cat in post.categories %}
      {% unless all_cats contains cat %}
        {% assign all_cats = all_cats | push: cat %}
      {% endunless %}
    {% endfor %}
  {% endfor %}

  <div class="filter-toolbar">
    <div class="filter-bar" role="group" aria-label="Lọc bài viết theo danh mục">
      <button type="button" class="btn btn-soft blog-cat-btn is-active" data-category="all">Tất cả</button>
      {% for cat in all_cats %}
        <button type="button" class="btn btn-soft blog-cat-btn" data-category="{{ cat | downcase | escape }}">{{ cat }}</button>
      {% endfor %}
    </div>
    <input
      id="blog-search"
      type="search"
      class="filter-search"
      placeholder="Lọc nhanh bài viết..."
      aria-label="Lọc nhanh bài viết"
    >
  </div>

  <p id="blog-filter-count" class="muted search-count">Hiển thị {{ site.posts.size }} bài viết.</p>

  <div class="post-list">
    {% for post in site.posts %}
      {% assign cat_str = post.categories | join: "," | downcase %}
      <article
        class="card post-card"
        data-categories="{{ cat_str | escape }}"
        data-text="{{ post.title | append: ' ' | append: post.description | append: ' ' | append: cat_str | downcase | escape }}"
      >
        {% if post.image %}
          <a href="{{ post.url | relative_url }}">
            <img
              class="post-thumb"
              src="{{ post.image | relative_url }}"
              alt="{{ post.image_alt | default: post.title }}"
            >
          </a>
        {% endif %}
        <div class="post-card-body">
          <p class="meta-date">
            {{ post.date | date: "%d/%m/%Y" }}
            {% if post.categories and post.categories.size > 0 %}
              · {{ post.categories | join: ", " }}
            {% endif %}
          </p>
          <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
          <p>{{ post.description | default: post.excerpt | strip_html | truncate: 150 }}</p>
          {% if post.tags and post.tags.size > 0 %}
            <div class="tag-row">
              {% for tag in post.tags %}
                <span class="pill-badge">#{{ tag }}</span>
              {% endfor %}
            </div>
          {% endif %}
        </div>
      </article>
    {% endfor %}
  </div>

  <script>
    (function () {
      var btns = document.querySelectorAll(".blog-cat-btn");
      var input = document.getElementById("blog-search");
      var cards = document.querySelectorAll(".post-card");
      var countEl = document.getElementById("blog-filter-count");
      var activeCat = "all";

      function norm(s) {
        return (s || "").toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "");
      }

      function applyFilter() {
        var q = norm(input ? input.value.trim() : "");
        var visible = 0;

        cards.forEach(function (card) {
          var cats = (card.dataset.categories || "").split(",").filter(Boolean);
          var matchCat = activeCat === "all" || cats.indexOf(activeCat) !== -1;
          var matchQ = !q || norm(card.dataset.text || "").indexOf(q) !== -1;
          var show = matchCat && matchQ;
          card.hidden = !show;
          if (show) visible++;
        });

        if (countEl) countEl.textContent = "Hiển thị " + visible + " bài viết.";
      }

      btns.forEach(function (btn) {
        btn.addEventListener("click", function () {
          activeCat = btn.dataset.category || "all";
          btns.forEach(function (b) { b.classList.toggle("is-active", b === btn); });
          applyFilter();
        });
      });

      if (input) input.addEventListener("input", applyFilter);
    })();
  </script>
{% else %}
  <div class="card">
    <p class="muted">Chưa có bài viết nào trong <code>_posts/</code>.</p>
  </div>
{% endif %}
