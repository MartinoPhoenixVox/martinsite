---
layout: default
title: Dấu trang
description: Các bài viết, chương sách, manga và dự án bạn đã đánh dấu trên Martinsite.
back_url: /
back_label: Trang chủ
---

<section class="page-head">
  <h1>Dấu trang của tôi</h1>
  <p class="muted">Lưu cục bộ trên trình duyệt này. Bạn có thể bấm xóa bất cứ lúc nào.</p>
</section>

<div class="filter-toolbar">
  <p id="bm-count" class="muted">Đang tải dấu trang...</p>
  <button type="button" id="bm-clear" class="btn btn-soft">Xóa tất cả</button>
</div>

<div id="bm-list" class="portfolio-grid"></div>

<script>
  (function () {
    var KEY = "martinsite-bookmarks";
    var listEl = document.getElementById("bm-list");
    var countEl = document.getElementById("bm-count");
    var clearBtn = document.getElementById("bm-clear");

    function loadBM() {
      try { return JSON.parse(localStorage.getItem(KEY) || "[]"); }
      catch (e) { return []; }
    }

    function saveBM(list) {
      try { localStorage.setItem(KEY, JSON.stringify(list)); }
      catch (e) {}
    }

    function esc(s) {
      return String(s || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function render() {
      var list = loadBM();
      countEl.textContent = "Đã lưu " + list.length + " dấu trang.";
      clearBtn.hidden = list.length === 0;

      if (!list.length) {
        listEl.innerHTML = '<div class="card"><p class="muted">Chưa có dấu trang nào. Hãy bấm <strong>☆ Lưu dấu trang</strong> ở bất kỳ bài viết, chương sách hay manga nào.</p></div>';
        return;
      }

      listEl.innerHTML = list.map(function (it, i) {
        return (
          '<article class="card">' +
          '<span class="pill-badge">' + esc(it.type) + '</span>' +
          '<h2><a href="' + esc(it.url) + '">' + esc(it.title) + '</a></h2>' +
          '<p class="muted">Lưu ngày: ' + esc(it.savedAt || "") + '</p>' +
          '<button type="button" class="btn btn-soft bm-remove" data-index="' + i + '">Bỏ lưu</button>' +
          '</article>'
        );
      }).join("");

      listEl.querySelectorAll(".bm-remove").forEach(function (btn) {
        btn.addEventListener("click", function () {
          var next = loadBM();
          next.splice(Number(btn.dataset.index), 1);
          saveBM(next);
          render();
        });
      });
    }

    clearBtn.addEventListener("click", function () {
      saveBM([]);
      render();
    });

    render();
  })();
</script>
