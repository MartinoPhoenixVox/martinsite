---
layout: default
title: Tìm kiếm
description: Tìm kiếm video, playlist video, manga, sách, dự án và bài viết trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Tìm kiếm</h1>
  <p class="muted">Tìm theo từ khóa (hỗ trợ cả không dấu) và lọc theo loại nội dung.</p>
</section>

<div class="card search-controls">
  <input
    id="search-input"
    type="search"
    placeholder="Nhập từ khóa (VD: sakura, game, vlog...)"
    aria-label="Từ khóa tìm kiếm"
  >
  <select id="search-type" aria-label="Loại nội dung">
    <option value="all">Tất cả loại</option>
    <option value="course">Môn học</option>
    <option value="lesson">Bài học</option>
    <option value="video">Video</option>
    <option value="playlist">Playlist video</option>
    <option value="manga">Manga</option>
    <option value="book">Sách</option>
    <option value="project">Dự án</option>
    <option value="post">Bài viết</option>
  </select>
</div>

<p id="search-count" class="muted search-count">Đang tải chỉ mục...</p>
<div id="search-results" class="portfolio-grid"></div>

<script>
  (function () {
    var indexUrl = "{{ '/assets/search-index.json' | relative_url }}";
    var input = document.getElementById("search-input");
    var select = document.getElementById("search-type");
    var countEl = document.getElementById("search-count");
    var out = document.getElementById("search-results");
    var items = [];

    function norm(s) {
      return (s || "")
        .toLowerCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "");
    }

    function escapeHtml(s) {
      return String(s || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function render() {
      var q = norm(input.value.trim());
      var type = select.value;

      var filtered = items.filter(function (it) {
        var matchType = type === "all" || it.type === type;
        var hay = norm([it.title, it.summary, it.category, it.status, it.label].join(" "));
        var matchQ = !q || hay.indexOf(q) !== -1;
        return matchType && matchQ;
      });

      countEl.textContent = "Tìm thấy " + filtered.length + " mục.";

      if (!filtered.length) {
        out.innerHTML = '<div class="card"><p class="muted">Không có kết quả phù hợp.</p></div>';
        return;
      }

      out.innerHTML = filtered.map(function (it) {
        var statusBadge = it.status
          ? ' <span class="pill-badge">' + escapeHtml(it.status) + "</span>"
          : "";
        return (
          '<article class="card">' +
          '<span class="pill-badge">' + escapeHtml(it.label) + "</span>" +
          statusBadge +
          '<h2><a href="' + escapeHtml(it.url) + '">' + escapeHtml(it.title) + "</a></h2>" +
          "<p>" + escapeHtml(it.summary || "") + "</p>" +
          "</article>"
        );
      }).join("");
    }

    fetch(indexUrl)
      .then(function (r) {
        if (!r.ok) throw new Error("HTTP " + r.status);
        return r.json();
      })
      .then(function (data) {
        items = Array.isArray(data) ? data : [];
        render();
      })
      .catch(function () {
        countEl.textContent = "";
        out.innerHTML = '<div class="card"><p class="muted">Chưa tải được chỉ mục tìm kiếm.</p></div>';
      });

    input.addEventListener("input", render);
    select.addEventListener("change", render);
  })();
</script>
