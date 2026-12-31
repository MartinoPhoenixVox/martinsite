---
layout: default
title: Bài học
description: Danh sách môn học và bài học theo chu trình gợi nhớ, luyện tập và ôn tập cách quãng.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Bài học</h1>
  <p class="muted">Học từng ý ngắn → tự nhớ lại → làm bài tập → xem giải thích → ôn lại đúng nhịp.</p>
</section>

<div class="card filter-toolbar">
  <div class="filter-bar" role="group" aria-label="Lọc môn học">
    <button type="button" class="btn btn-soft course-filter-btn is-active" data-level="all">Tất cả</button>
    <button type="button" class="btn btn-soft course-filter-btn" data-level="Cần ôn">Cần ôn</button>
    <button type="button" class="btn btn-soft course-filter-btn" data-level="Đang vững">Đang vững</button>
  </div>
  <div class="font-size-bar" role="group" aria-label="Cỡ chữ">
    <button type="button" class="btn btn-soft" data-font-scale="0.95">A-</button>
    <button type="button" class="btn btn-soft" data-font-scale="1">A</button>
    <button type="button" class="btn btn-soft" data-font-scale="1.15">A+</button>
  </div>
</div>

{% if site.courses.size > 0 %}
  <div class="book-grid">
    {% for course in site.courses %}
      {% assign course_lessons = site.lessons | where: "course", course.course_id %}
      <article class="card book-card course-card" data-course="{{ course.course_id }}">
        <div class="book-body">
          {% if course.subject %}
            <span class="pill-badge">{{ course.subject }}</span>
          {% endif %}
          <span class="pill-badge">{{ course_lessons.size }} bài học</span>
          <h2><a href="{{ course.url | relative_url }}">{{ course.title }}</a></h2>
          <p>{{ course.description }}</p>
          <p class="muted course-progress-text" data-course-progress="{{ course.course_id }}">
            Đang tải tiến độ...
          </p>
        </div>
      </article>
    {% endfor %}
  </div>
{% else %}
  <div class="card">
    <p class="muted">Chưa có môn học nào trong <code>_courses/</code>.</p>
  </div>
{% endif %}

<section class="home-section">
  <h2>Nhắc ôn tập hôm nay (cách quãng nhẹ nhàng)</h2>
  <p class="muted">Không dùng điểm số hay chuỗi ngày — chỉ gợi ý các bài đã đến lịch xem lại.</p>
  <div id="due-review-list" class="portfolio-grid"></div>
</section>

<script>
  (function () {
    var KEY = "martinsite-lesson-progress";
    var FONT_KEY = "martinsite-font-scale";
    var root = document.documentElement;

    function loadProg() {
      try { return JSON.parse(localStorage.getItem(KEY) || "{}"); }
      catch (e) { return {}; }
    }

    function applyFont(scale) {
      root.style.setProperty("--lesson-font-scale", String(scale));
      try { localStorage.setItem(FONT_KEY, String(scale)); } catch (e) {}
    }

    var savedScale = 1;
    try { savedScale = parseFloat(localStorage.getItem(FONT_KEY) || "1") || 1; } catch (e) {}
    applyFont(savedScale);

    document.querySelectorAll("[data-font-scale]").forEach(function (btn) {
      btn.addEventListener("click", function () {
        applyFont(parseFloat(btn.dataset.fontScale) || 1);
      });
    });

    var prog = loadProg();
    var now = Date.now();
    var due = [];

    document.querySelectorAll("[data-course-progress]").forEach(function (el) {
      var cid = el.dataset.courseProgress;
      var entries = Object.values(prog).filter(function (x) { return x.course === cid; });
      var strong = entries.filter(function (x) { return x.mastery === "strong"; }).length;
      el.textContent = "Đã vững: " + strong + " bài · Đã mở: " + entries.length + " bài";
    });

    Object.keys(prog).forEach(function (id) {
      var item = prog[id];
      if (item.nextReview && item.nextReview <= now) due.push(item);
    });

    var dueBox = document.getElementById("due-review-list");
    if (!dueBox) return;
    if (!due.length) {
      dueBox.innerHTML = '<div class="card"><p class="muted">Hôm nay chưa có bài nào cần ôn lại. Mở 1 bài bất kỳ để bắt đầu chu trình.</p></div>';
      return;
    }

    dueBox.innerHTML = due.map(function (it) {
      return (
        '<article class="card">' +
        '<span class="pill-badge">' + (it.subject || "Bài học") + '</span>' +
        '<h3><a href="' + it.url + '">' + it.title + '</a></h3>' +
        '<p class="muted">Lần ôn tiếp theo đã tới — đọc lại ý chính và làm 1 câu tự hỏi.</p>' +
        '</article>'
      );
    }).join("");
  })();
</script>
