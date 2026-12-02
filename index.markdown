---
layout: default
title: Home
---
<div class="home-intro">
<div class="home-intro__text">
<h1>Welcome to the LaMarche Lab</h1>
<p>We are a cancer immunology lab in the Department of Pathology and the Yale Cancer Biology Institute. Working closely with both physicians and basic scientists, we combine high-dimensional profiling of cancer patient tissues with detailed mechanistic studies in mouse models to develop new immunotherapies for solid tumors.</p>
</div>
<div class="video-card" data-video-id="5YJStYiEgQg">
<button class="video-card__play" type="button" aria-label="Play video: LaMarche Lab">
<img src="https://i.ytimg.com/vi/5YJStYiEgQg/hqdefault.jpg" alt="" loading="lazy">
<span class="video-card__icon" aria-hidden="true"></span>
</button>
</div>
</div>
%<section class="home-pillars">
%<div class="home-pillar"><h3>Human tissue profiling</h3><p>High-dimensional analysis of tissues from cancer patients to see what the immune system is doing inside tumors.</p></div>
%<div class="home-pillar"><h3>Mechanistic mouse models</h3><p>Detailed studies in mouse models to test how specific immune pathways shape tumor growth and response.</p></div>
%<div class="home-pillar"><h3>New immunotherapies</h3><p>Translating what we learn, together with physicians, into new treatments for solid tumors.</p></div>
</section>
<script>
document.querySelectorAll('.video-card').forEach(function (card) {
  card.querySelector('.video-card__play').addEventListener('click', function () {
    var iframe = document.createElement('iframe');
    iframe.src = 'https://www.youtube-nocookie.com/embed/' + card.dataset.videoId + '?autoplay=1&rel=0';
    iframe.title = 'LaMarche Lab video';
    iframe.allow = 'autoplay; encrypted-media; picture-in-picture; fullscreen';
    iframe.allowFullscreen = true;
    card.innerHTML = '';
    card.appendChild(iframe);
  });
});
</script>
