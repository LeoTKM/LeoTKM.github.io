---
layout: default
---
<div style="margin-top:50px">
<style>
    .typewriter h1 {
        font-family: monospace;
        overflow: hidden;
        border-right: .15em solid orange;
        white-space: nowrap;
        margin: 0 auto;
        letter-spacing: .0em;
        animation: 
            typing 4.5s steps(50, end),
            blink-caret .75s step-end infinite;
    }
    @keyframes typing {
        from { width: 0 }
        to { width: 100% }
    }
    @keyframes blink-caret {
        from, to { border-color: transparent }
        50% { border-color: orange; }
    }
    /* ---------- interactive globe ---------- */
    .globe-wrap {
        position: relative;
        flex-shrink: 0;
        width: 300px;
        height: 300px;
        border-radius: 10px;
        overflow: hidden;
        cursor: grab;
        user-select: none;
        -webkit-user-select: none;
        touch-action: none;
    }
    .globe-wrap.dragging { cursor: grabbing; }
    .globe-wrap canvas { display: none; width: 300px; height: 300px; }
    .globe-wrap.ready canvas { display: block; }
    .globe-wrap.ready .globe-fallback { display: none; }
    .globe-fallback { width: 300px; height: 300px; border-radius: 10px; }
    .globe-label {
        position: absolute;
        left: 50%;
        bottom: 10px;
        transform: translateX(-50%);
        font: inherit;
        font-size: 0.8em;
        padding: 2px 10px;
        border-radius: 999px;
        background: rgba(255, 255, 255, 0.85);
        color: rgb(53, 119, 178);
        white-space: nowrap;
        pointer-events: none;
        opacity: 0;
        transition: opacity .2s;
    }
    .globe-label.show { opacity: 1; }
    .globe-hint {
        position: absolute;
        top: 8px;
        right: 10px;
        font: inherit;
        font-size: 0.7em;
        color: rgba(53, 119, 178, 0.6);
        pointer-events: none;
        transition: opacity .6s;
    }
</style>

<!-- <div class="typewriter">
    <h1>Hey, I'm Leo. Welcome to my site!✌️</h1>
</div> -->
<h1>Leo Wang</h1>
<div style="display: flex;">
<h4 >I am a third-year undergraduate student at the University of Toronto, pursuing a double major in Computer Science and Physics.</h4>
</div>
<div style="display: flex;">
<div class="globe-wrap" id="globe-wrap">
    <img class="globe-fallback" src="/assets/img/Map.png" alt="Map">
    <canvas id="globe" width="300" height="300"></canvas>
    <div class="globe-hint" id="globe-hint">drag me</div>
    <div class="globe-label" id="globe-label"></div>
</div>
<!-- <h4 style="margin-left: 15px">I am also an Electrical member for the University of Toronto Aerospace Team</h4> -->
<h4 style="margin-left: 15px">I am also an Electrical member for the <i><a href="https://www.utat.ca/" style="color:rgb(53, 119, 178);">University of Toronto Aerospace Team</a></i>

<div style="margin-top: 5px"></div>
During the summer of 2026, I worked as a researcher at the <i><a href="https://rvl.cs.toronto.edu/" style="color:rgb(197, 153, 31);">RVL Lab</a></i> under the supervision of Prof. Florian Shkurti.
</h4>

</div>
</div>

<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script src="https://cdn.jsdelivr.net/npm/topojson-client@3"></script>
<script>
(function () {
  var wrap = document.getElementById('globe-wrap');
  var canvas = document.getElementById('globe');
  var label = document.getElementById('globe-label');
  var hint = document.getElementById('globe-hint');
  if (!window.d3 || !window.topojson) return; // keep the fallback image
  var SIZE = 300, R = 135;
  var BLUE = 'rgb(53, 119, 178)', GOLD = 'rgb(197, 153, 31)', ORANGE = 'orange';
  var HOME = [-79.38, 43.65]; // Toronto
  var HOME_ROT = [-HOME[0], -HOME[1] + 15, 0];
  var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var dpr = window.devicePixelRatio || 1;
  canvas.width = SIZE * dpr;
  canvas.height = SIZE * dpr;
  var ctx = canvas.getContext('2d');
  ctx.scale(dpr, dpr);
  var proj = d3.geoOrthographic().scale(R).translate([SIZE / 2, SIZE / 2]).clipAngle(90).rotate(HOME_ROT);
  var path = d3.geoPath(proj, ctx);
  var graticule = d3.geoGraticule10();
  var countries = [], hovered = null, dragging = false, idleSince = 0, pointer = null, flying = false;
  function homeVisible() {
    var r = proj.rotate();
    return d3.geoDistance(HOME, [-r[0], -r[1]]) < Math.PI / 2 - 0.05;
  }
  function draw(t) {
    ctx.clearRect(0, 0, SIZE, SIZE);
    // ocean
    var g = ctx.createRadialGradient(SIZE / 2 - 40, SIZE / 2 - 40, 10, SIZE / 2, SIZE / 2, R);
    g.addColorStop(0, '#f4f8fc');
    g.addColorStop(1, '#cfe0f0');
    ctx.beginPath(); path({ type: 'Sphere' }); ctx.fillStyle = g; ctx.fill();
    // grid
    ctx.beginPath(); path(graticule); ctx.strokeStyle = 'rgba(53, 119, 178, 0.15)'; ctx.lineWidth = 0.5; ctx.stroke();
    // land
    for (var i = 0; i < countries.length; i++) {
      var c = countries[i];
      ctx.beginPath(); path(c);
      ctx.fillStyle = c === hovered ? GOLD : BLUE;
      ctx.globalAlpha = c === hovered ? 1 : 0.85;
      ctx.fill();
    }
    ctx.globalAlpha = 1;
    ctx.beginPath(); path({ type: 'FeatureCollection', features: countries });
    ctx.strokeStyle = 'rgba(255, 255, 255, 0.6)'; ctx.lineWidth = 0.4; ctx.stroke();
    // rim
    ctx.beginPath(); path({ type: 'Sphere' }); ctx.strokeStyle = 'rgba(53, 119, 178, 0.5)'; ctx.lineWidth = 1; ctx.stroke();
    // Toronto marker with a pulsing ring
    if (homeVisible()) {
      var p = proj(HOME);
      var phase = reduceMotion ? 0.5 : (t / 1600) % 1;
      ctx.beginPath(); ctx.arc(p[0], p[1], 4 + phase * 14, 0, 2 * Math.PI);
      ctx.strokeStyle = 'rgba(255, 165, 0, ' + (1 - phase) + ')'; ctx.lineWidth = 2; ctx.stroke();
      ctx.beginPath(); ctx.arc(p[0], p[1], 4, 0, 2 * Math.PI);
      ctx.fillStyle = ORANGE; ctx.fill();
      ctx.strokeStyle = '#fff'; ctx.lineWidth = 1.5; ctx.stroke();
    }
  }
  function nearHome(m) {
    if (!homeVisible()) return false;
    var p = proj(HOME);
    return Math.hypot(m[0] - p[0], m[1] - p[1]) < 10;
  }
  function updateHover() {
    if (!pointer || dragging) { hovered = null; label.classList.remove('show'); return; }
    if (nearHome(pointer)) {
      hovered = null;
      label.textContent = '📍 Toronto, ON (double-click to come back)';
      label.classList.add('show');
      return;
    }
    var ll = proj.invert(pointer), found = null;
    var r = proj.rotate();
    if (ll && d3.geoDistance(ll, [-r[0], -r[1]]) < Math.PI / 2) {
      for (var i = 0; i < countries.length; i++) {
        if (d3.geoContains(countries[i], ll)) { found = countries[i]; break; }
      }
    }
    hovered = found;
    if (found && found.properties && found.properties.name) {
      label.textContent = found.properties.name;
      label.classList.add('show');
    } else {
      label.classList.remove('show');
    }
  }
  function localPoint(e) {
    var b = canvas.getBoundingClientRect();
    return [e.clientX - b.left, e.clientY - b.top];
  }
  // drag to spin
  var start = null, startRot = null;
  canvas.addEventListener('pointerdown', function (e) {
    dragging = true; flying = false;
    wrap.classList.add('dragging');
    hint.style.opacity = 0;
    start = [e.clientX, e.clientY];
    startRot = proj.rotate();
    canvas.setPointerCapture(e.pointerId);
    updateHover();
  });
  canvas.addEventListener('pointermove', function (e) {
    pointer = localPoint(e);
    if (dragging) {
      var k = 75 / R;
      var lambda = startRot[0] + (e.clientX - start[0]) * k;
      var phi = Math.max(-80, Math.min(80, startRot[1] - (e.clientY - start[1]) * k));
      proj.rotate([lambda, phi, 0]);
    }
    updateHover();
  });
  function endDrag() {
    dragging = false;
    wrap.classList.remove('dragging');
    idleSince = performance.now();
  }
  canvas.addEventListener('pointerup', endDrag);
  canvas.addEventListener('pointercancel', endDrag);
  canvas.addEventListener('pointerleave', function () { pointer = null; updateHover(); });
  // double-click flies home
  canvas.addEventListener('dblclick', function () {
    var from = proj.rotate();
    var to = [HOME_ROT[0] + Math.round((from[0] - HOME_ROT[0]) / 360) * 360, HOME_ROT[1], 0];
    var interp = d3.interpolate(from, to), t0 = performance.now();
    flying = true;
    (function step(now) {
      if (!flying) return;
      var k = Math.min(1, (now - t0) / 1200);
      proj.rotate(interp(d3.easeCubicInOut(k)));
      if (k < 1) requestAnimationFrame(step);
      else { flying = false; idleSince = performance.now(); }
    })(t0);
  });
  // animation loop: slow auto-spin, paused while interacting
  var last = performance.now();
  function frame(now) {
    var dt = now - last; last = now;
    if (!reduceMotion && !dragging && !flying && !pointer && now - idleSince > 1500) {
      var r = proj.rotate();
      proj.rotate([r[0] + dt * 0.006, r[1], 0]);
    }
    draw(now);
    requestAnimationFrame(frame);
  }
  fetch('https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json')
    .then(function (res) { return res.json(); })
    .then(function (world) {
      countries = topojson.feature(world, world.objects.countries).features;
      wrap.classList.add('ready');
      requestAnimationFrame(frame);
    })
    .catch(function () { /* fallback image stays visible */ });
})();
</script>