---
layout: default
title: Chơi game
description: Chơi trực tiếp các game HTML5/Godot trên Martinsite.
back_url: /projects/
back_label: Về Dự án
---

<section class="page-head">
  <h1 id="game-title">Đang tải trình chơi...</h1>
  <p class="muted" id="game-desc"></p>
</section>

<div class="card game-stage-card">
  <div class="game-frame-wrap">
    <iframe
      id="game-iframe"
      title="Trình chơi game"
      loading="lazy"
      allow="autoplay; fullscreen; gamepad"
      allowfullscreen
    ></iframe>
  </div>
  <div class="video-actions">
    <button type="button" id="btn-fullscreen" class="btn btn-soft">Toàn màn hình</button>
    <a id="btn-external" class="btn btn-soft" href="#" target="_blank" rel="noopener noreferrer">Mở tab riêng ↗</a>
  </div>
</div>

<script>
  (function () {
    var GAMES = {
      "ecclesia-quest": {
        title: "Ecclesia Quest",
        desc: "Game 2D RPG / Gacha (Godot Web).",
        embedUrl: "https://itch.io/embed-upload/5899033/hatch?path=%2F",
        pageUrl: "[https://YOUR-USERNAME.itch.io/ecclesia-quest](https://martinophoenixvox.itch.io/ecclesia-quest)"
      }
    };

    var params = new URLSearchParams(window.location.search);
    var key = params.get("game") || "ecclesia-quest";
    var g = GAMES[key] || GAMES["ecclesia-quest"];

    document.getElementById("game-title").textContent = g.title;
    document.getElementById("game-desc").textContent = g.desc;

    var iframe = document.getElementById("game-iframe");
    iframe.src = g.embedUrl;
    iframe.title = g.title;

    var ext = document.getElementById("btn-external");
    if (ext) ext.href = g.pageUrl;

    var fsBtn = document.getElementById("btn-fullscreen");
    if (fsBtn) {
      fsBtn.addEventListener("click", function () {
        var wrap = document.querySelector(".game-frame-wrap");
        if (wrap && wrap.requestFullscreen) wrap.requestFullscreen();
      });
    }
  })();
</script>
