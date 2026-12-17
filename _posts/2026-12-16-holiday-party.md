---
layout: post
title: Roseland ARC Holiday Party
subtitle: Club Meeting & Dinner at Frank's Pizza
cover-img: /assets/img/franks-pizza.png
thumbnail-img: /assets/img/2026-dec-holiday/20261216_191124.jpg
share-img: /assets/img/2026-dec-holiday/20261216_191124.jpg
tags: [holiday,dinner,party,pizza]
---

On Wednesday, December 16th, 2026, members of the Roseland Amateur Radio Club gathered at Frank's Pizza in Roseland at 7 PM for the club's annual holiday party and December meeting.

The evening was chilly and breezy, with temperatures around 37°F at the evening gathering, following a rainy start to the day. It was a welcome evening to spend indoors with friends.

As in previous years, the evening combined a brief club meeting with an informal holiday dinner. It was an opportunity to catch up with fellow members, reflect on the year's activities, and look ahead to another year of amateur radio.

With the club meeting out of the way, the evening turned to good food and conversation. Members enjoyed a variety of pizzas, appetizers, and Italian dishes, with plenty of time to exchange stories, discuss amateur radio, and enjoy one another's company. A decorated cake provided a sweet finish to the meal.

The holiday dinner was a fitting way to close out 2026 and celebrate the friendships that make our local amateur radio community so special. Thank you to everyone who joined us at Frank's Pizza, and to Maurice for capturing the evening in photographs.

**Happy Holidays from the Roseland Amateur Radio Club!**

---

## Photos from the Holiday Party

<style>
/* Photo essay: preserve the original portrait and landscape proportions. */
.rarc-holiday-gallery {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  align-items: start;
  gap: clamp(7px, 1.3vw, 13px);
  margin: 1.3rem auto 1.5rem;
  max-width: 1000px;
}
.rarc-holiday-tile {
  position: relative;
  display: block;
  overflow: hidden;
  border-radius: 10px;
  background: #eceef0;
  box-shadow: 0 1px 3px #17212a1a;
  isolation: isolate;
}
.rarc-holiday-feature { grid-column: span 12; }
.rarc-holiday-wide { grid-column: span 6; }
.rarc-holiday-portrait { grid-column: span 3; }
.rarc-holiday-detail { grid-column: span 4; }
.rarc-holiday-gallery .rarc-holiday-tile img {
  display: block;
  width: 100%;
  height: auto;
  max-width: none;
  margin: 0;
  border: 0;
  border-radius: 0;
  transition: filter .22s ease, transform .22s ease;
}
.rarc-holiday-feature-label {
  display: flex;
  position: absolute;
  inset: auto 0 0;
  padding: 2.5rem 1rem .9rem;
  align-items: flex-end;
  justify-content: space-between;
  gap: .5rem;
  background: linear-gradient(transparent, rgba(0,0,0,.76));
  color: #fff;
  font: 600 clamp(.9rem, 2vw, 1.2rem)/1.4 system-ui, sans-serif;
  pointer-events: none;
}
.rarc-holiday-feature-label span {
  font-size: .78rem;
  font-weight: 500;
  white-space: nowrap;
}
@media (hover: hover) and (pointer: fine) {
  .rarc-holiday-tile:hover img { filter: brightness(1.05); transform: scale(1.025); }
}
.rarc-holiday-tile:focus-visible,
#rarc-holiday-viewer button:focus-visible,
#rarc-holiday-viewer a:focus-visible {
  outline: 3px solid #51a8ff;
  outline-offset: 3px;
}
.rarc-holiday-gallery-hint {
  font: 400 .91rem/1.5 system-ui, sans-serif;
  opacity: .8;
  margin-bottom: .65rem;
}
@media (max-width: 575px) {
  .rarc-holiday-gallery { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .rarc-holiday-feature, .rarc-holiday-wide, .rarc-holiday-detail { grid-column: span 2; }
  .rarc-holiday-portrait { grid-column: span 1; }
  .rarc-holiday-tile { border-radius: 7px; }
}

/* Native dialog stays above the site's navbar and other fixed controls. */
html.rarc-holiday-modal-open { overflow: hidden; }
#rarc-holiday-viewer {
  box-sizing: border-box;
  position: fixed;
  inset: 0;
  margin: auto;
  width: min(1200px, calc(100vw - 32px));
  height: min(900px, calc(100vh - 32px));
  height: min(900px, calc(100dvh - 32px));
  max-width: none;
  max-height: none;
  padding: 0;
  border: 1px solid #ffffff26;
  border-radius: 14px;
  background: #101216;
  color: #f6f7f9;
  overflow: hidden;
  font: 400 .95rem/1.4 system-ui, sans-serif;
  box-shadow: 0 20px 70px #0008;
}
#rarc-holiday-viewer[open] {
  display: grid;
  grid-template-rows: auto minmax(0, 1fr) auto;
}
#rarc-holiday-viewer::backdrop { background: rgba(0, 0, 0, .88); }
.rarc-holiday-toolbar, .rarc-holiday-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 16px;
  background: #191c22;
}
.rarc-holiday-toolbar { border-bottom: 1px solid #ffffff16; }
.rarc-holiday-footer { border-top: 1px solid #ffffff16; }
.rarc-holiday-viewer-heading { min-width: 0; }
.rarc-holiday-viewer-heading strong { display: block; font-size: .98rem; }
#rarc-holiday-count { font-size: .8rem; color: #bec4cf; font-variant-numeric: tabular-nums; }
#rarc-holiday-viewer button, #rarc-holiday-original {
  appearance: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 8px 13px;
  min-height: 44px;
  min-width: 44px;
  color: #f6f7f9;
  background: #ffffff0c;
  border: 1px solid #ffffff30;
  border-radius: 8px;
  text-decoration: none;
  font: inherit;
  cursor: pointer;
  white-space: nowrap;
}
#rarc-holiday-viewer button:hover, #rarc-holiday-original:hover { background: #ffffff20; }
#rarc-holiday-close { font-size: 1.4rem !important; }
#rarc-holiday-stage {
  position: relative;
  display: grid;
  place-items: center;
  min-width: 0;
  min-height: 0;
  padding: 8px;
  overflow: hidden;
  touch-action: pan-y pinch-zoom;
  background: #101216;
}
#rarc-holiday-stage img {
  position: absolute;
  inset: 8px;
  width: calc(100% - 16px);
  height: calc(100% - 16px);
  max-width: none;
  max-height: none;
  object-fit: contain;
  margin: 0;
  border: 0;
  opacity: 1;
  transition: opacity .2s ease;
}
#rarc-holiday-stage.is-loading img { opacity: 0; }
#rarc-holiday-status {
  z-index: 1;
  text-align: center;
  padding: 10px;
  color: #c6ccd6;
}
#rarc-holiday-status[hidden] { display: none; }
#rarc-holiday-caption {
  flex: 1;
  min-width: 0;
  text-align: center;
  font-size: .86rem;
  line-height: 1.4;
  color: #e1e4eb;
}
.rarc-holiday-arrow { font-size: 1.4rem; line-height: 1; }
@media (max-width: 600px) {
  #rarc-holiday-viewer {
    width: 100vw;
    height: 100vh;
    height: 100dvh;
    border: 0;
    border-radius: 0;
  }
  .rarc-holiday-toolbar, .rarc-holiday-footer { padding: 8px 10px; gap: 8px; }
  .rarc-holiday-footer { padding-bottom: max(8px, env(safe-area-inset-bottom)); }
  #rarc-holiday-viewer button, #rarc-holiday-original { padding: 7px 10px; }
  #rarc-holiday-caption { font-size: .8rem; }
  .rarc-holiday-nav-word { display: none; }
}
@media (prefers-reduced-motion: reduce) {
  .rarc-holiday-gallery .rarc-holiday-tile img, #rarc-holiday-stage img { transition: none; }
  .rarc-holiday-tile:hover img { transform: none; }
}
</style>

<p class="rarc-holiday-gallery-hint">18 photos &middot; Select any photo to enlarge it and browse the entire gallery.</p>

<div class="rarc-holiday-gallery" id="rarc-holiday-gallery">
  <a class="rarc-holiday-tile rarc-holiday-feature" href="/assets/img/2026-dec-holiday/20261216_200151.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Club members gathered around the dinner table">
    <img src="/assets/img/2026-dec-holiday/20261216_200151.jpg" alt="Club members gathered around the dinner table" width="4000" height="2252" loading="lazy" decoding="async">
    <span class="rarc-holiday-feature-label" aria-hidden="true">Holiday dinner <span>18 photos&nbsp; ↗</span></span>
  </a>
  <a class="rarc-holiday-tile rarc-holiday-wide" href="/assets/img/2026-dec-holiday/20261216_191048.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Frank's Pizza storefront on the evening of the party">
    <img src="/assets/img/2026-dec-holiday/20261216_191048.jpg" alt="Frank's Pizza storefront on the evening of the party" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-wide" href="/assets/img/2026-dec-holiday/20261216_191124.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Two attendees seated together">
    <img src="/assets/img/2026-dec-holiday/20261216_191124.jpg" alt="Two attendees seated together" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_184838.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Club member seated at Frank's Pizza">
    <img src="/assets/img/2026-dec-holiday/20261216_184838.jpg" alt="Club member seated at Frank's Pizza" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_184945.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Portrait of a club member at the restaurant">
    <img src="/assets/img/2026-dec-holiday/20261216_184945.jpg" alt="Portrait of a club member at the restaurant" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_185543.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Club member arriving for the holiday gathering">
    <img src="/assets/img/2026-dec-holiday/20261216_185543.jpg" alt="Club member arriving for the holiday gathering" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_185944.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Club member at Frank's Pizza">
    <img src="/assets/img/2026-dec-holiday/20261216_185944.jpg" alt="Club member at Frank's Pizza" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-wide" href="/assets/img/2026-dec-holiday/20261216_191554.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Two attendees enjoying the evening together">
    <img src="/assets/img/2026-dec-holiday/20261216_191554.jpg" alt="Two attendees enjoying the evening together" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-wide" href="/assets/img/2026-dec-holiday/20261216_194936.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Two attendees at the dinner table">
    <img src="/assets/img/2026-dec-holiday/20261216_194936.jpg" alt="Two attendees at the dinner table" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_191359.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Club member arriving at the restaurant">
    <img src="/assets/img/2026-dec-holiday/20261216_191359.jpg" alt="Club member arriving at the restaurant" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_194228.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Two club members posing for a photo">
    <img src="/assets/img/2026-dec-holiday/20261216_194228.jpg" alt="Two club members posing for a photo" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_194246.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Attendees gathered near the dinner table">
    <img src="/assets/img/2026-dec-holiday/20261216_194246.jpg" alt="Attendees gathered near the dinner table" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-portrait" href="/assets/img/2026-dec-holiday/20261216_201932.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Club member enjoying dinner">
    <img src="/assets/img/2026-dec-holiday/20261216_201932.jpg" alt="Club member enjoying dinner" width="2252" height="4000" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-wide" href="/assets/img/2026-dec-holiday/20261216_200152.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Another group photo from the holiday dinner">
    <img src="/assets/img/2026-dec-holiday/20261216_200152.jpg" alt="Another group photo from the holiday dinner" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-wide" href="/assets/img/2026-dec-holiday/20261216_195958.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Assorted pizzas on the dinner table">
    <img src="/assets/img/2026-dec-holiday/20261216_195958.jpg" alt="Assorted pizzas on the dinner table" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-detail" href="/assets/img/2026-dec-holiday/20261216_200821.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Bruschetta served at dinner">
    <img src="/assets/img/2026-dec-holiday/20261216_200821.jpg" alt="Bruschetta served at dinner" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-detail" href="/assets/img/2026-dec-holiday/20261216_200950.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Italian entrée topped with melted cheese and tomato sauce">
    <img src="/assets/img/2026-dec-holiday/20261216_200950.jpg" alt="Italian entrée topped with melted cheese and tomato sauce" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
  <a class="rarc-holiday-tile rarc-holiday-detail" href="/assets/img/2026-dec-holiday/20261216_203502.jpg" target="_blank" rel="noopener noreferrer" aria-label="View photo: Decorated holiday dessert cake">
    <img src="/assets/img/2026-dec-holiday/20261216_203502.jpg" alt="Decorated holiday dessert cake" width="4000" height="2252" loading="lazy" decoding="async">
  </a>
</div>

<dialog id="rarc-holiday-viewer" aria-labelledby="rarc-holiday-viewer-title">
  <div class="rarc-holiday-toolbar">
    <div class="rarc-holiday-viewer-heading">
      <strong id="rarc-holiday-viewer-title">Roseland ARC Holiday Party</strong>
      <span id="rarc-holiday-count" aria-live="polite"></span>
    </div>
    <a id="rarc-holiday-original" href="/assets/img/2026-dec-holiday/20261216_200151.jpg" target="_blank" rel="noopener noreferrer">Original ↗</a>
    <button type="button" id="rarc-holiday-close" aria-label="Close photo viewer" autofocus>×</button>
  </div>
  <div id="rarc-holiday-stage">
    <span id="rarc-holiday-status" role="status" hidden></span>
  </div>
  <div class="rarc-holiday-footer">
    <button type="button" id="rarc-holiday-prev" aria-label="Previous photo"><span class="rarc-holiday-arrow" aria-hidden="true">‹</span><span class="rarc-holiday-nav-word">Previous</span></button>
    <span id="rarc-holiday-caption"></span>
    <button type="button" id="rarc-holiday-next" aria-label="Next photo"><span class="rarc-holiday-nav-word">Next</span><span class="rarc-holiday-arrow" aria-hidden="true">›</span></button>
  </div>
</dialog>

<script>
(function () {
  'use strict';
  const gallery = document.getElementById('rarc-holiday-gallery');
  const viewer = document.getElementById('rarc-holiday-viewer');
  if (!gallery || !viewer || typeof viewer.showModal !== 'function') return;

  const photos = Array.from(gallery.querySelectorAll('a.rarc-holiday-tile'));
  if (!photos.length) return;
  const stage = document.getElementById('rarc-holiday-stage');
  const status = document.getElementById('rarc-holiday-status');
  const count = document.getElementById('rarc-holiday-count');
  const caption = document.getElementById('rarc-holiday-caption');
  const original = document.getElementById('rarc-holiday-original');
  const closeButton = document.getElementById('rarc-holiday-close');
  let index = 0;
  let token = 0;
  let shown = null;
  let opener = null;
  let touch = null;

  function show(next) {
    index = (next + photos.length) % photos.length;
    const request = ++token;
    const link = photos[index];
    const alt = link.querySelector('img').alt;
    count.textContent = (index + 1) + ' / ' + photos.length;
    caption.textContent = alt;
    original.href = link.href;
    stage.classList.add('is-loading');
    status.hidden = false;
    status.textContent = 'Loading photo…';

    const pending = new Image();
    pending.alt = alt;
    pending.decoding = 'async';
    pending.draggable = false;
    function loaded() {
      if (request !== token || !viewer.open) return;
      if (shown) shown.remove();
      shown = pending;
      stage.prepend(shown);
      status.hidden = true;
      stage.classList.remove('is-loading');
    }
    function failed() {
      if (request !== token || !viewer.open) return;
      if (shown) { shown.remove(); shown = null; }
      status.textContent = 'Photo unavailable. Try the original or use Previous / Next.';
      stage.classList.remove('is-loading');
    }
    pending.onload = function () {
      if (typeof pending.decode === 'function') pending.decode().then(loaded, failed);
      else loaded();
    };
    pending.onerror = failed;
    pending.src = link.href;
  }

  photos.forEach(function (link, i) {
    link.addEventListener('click', function (event) {
      if (event.defaultPrevented || event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
      try { viewer.showModal(); } catch (error) { return; }
      event.preventDefault();
      opener = link;
      document.documentElement.classList.add('rarc-holiday-modal-open');
      show(i);
    });
  });
  document.getElementById('rarc-holiday-prev').addEventListener('click', function () { show(index - 1); });
  document.getElementById('rarc-holiday-next').addEventListener('click', function () { show(index + 1); });
  closeButton.addEventListener('click', function () { viewer.close(); });
  viewer.addEventListener('click', function (event) {
    if (event.target !== viewer) return;
    const bounds = viewer.getBoundingClientRect();
    if (event.clientX < bounds.left || event.clientX > bounds.right || event.clientY < bounds.top || event.clientY > bounds.bottom) viewer.close();
  });
  viewer.addEventListener('keydown', function (event) {
    if (event.altKey || event.ctrlKey || event.metaKey || event.shiftKey) return;
    if (event.key === 'ArrowLeft') { event.preventDefault(); show(index - 1); }
    if (event.key === 'ArrowRight') { event.preventDefault(); show(index + 1); }
  });
  stage.addEventListener('touchstart', function (event) {
    touch = event.touches.length === 1 ? { x: event.touches[0].clientX, y: event.touches[0].clientY } : null;
  }, { passive: true });
  stage.addEventListener('touchend', function (event) {
    const start = touch;
    touch = null;
    if (!start || event.touches.length || !event.changedTouches.length) return;
    const dx = event.changedTouches[0].clientX - start.x;
    const dy = event.changedTouches[0].clientY - start.y;
    if (Math.abs(dx) > 50 && Math.abs(dx) > Math.abs(dy) * 1.5) show(index + (dx < 0 ? 1 : -1));
  }, { passive: true });
  stage.addEventListener('touchcancel', function () { touch = null; });
  viewer.addEventListener('close', function () {
    if (viewer.open) return;
    ++token;
    touch = null;
    if (shown) { shown.remove(); shown = null; }
    stage.classList.remove('is-loading');
    status.hidden = true;
    document.documentElement.classList.remove('rarc-holiday-modal-open');
    if (opener) opener.focus({ preventScroll: true });
    opener = null;
  });
}());
</script>

*Photos courtesy of Maurice, KB2SUL.*
