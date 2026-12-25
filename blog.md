---
layout: default
title: Bài viết
description: Danh sách bài viết, ghi chú kỹ thuật và nhật ký cá nhân trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Bài viết</h1>
  <p class="muted">Sắp xếp theo thứ tự mới nhất.</p>
</section>

{% if site.posts.size > 0 %}
  <div class="post-list">
    {% for post in site.posts %}
      <article class="card post-card">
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
{% else %}
  <div class="card">
    <p class="muted">Chưa có bài viết nào trong <code>_posts/</code>.</p>
  </div>
{% endif %}
