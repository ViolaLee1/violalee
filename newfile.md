---
layout: default
title: Steph Curry
---

## Steph Curry
![Image](https://cdn.nba.com/headshots/nba/latest/1040x760/201939.png)
[Info](https://en.wikipedia.org/wiki/Stephen_Curry)

## Golden State Warriors
* **Steph Curry**
* Yaxel Lendeborg
* Jimmy Butler
* Draymond Green
* Brandon Podziemski
* DeAnthony Melton
* Moses Moody
* Charles Bassey
* Brandon Williams
* Gui Santos

<img id="bouncer" src="{{ '/warriors-logo.png' | relative_url }}" alt="Warriors Logo" style="position: fixed; top: 50px; left: 50px; width: 80px; z-index: 9999; pointer-events: none; user-select: none;">

<script>
  const bouncer = document.getElementById("bouncer");
  let x = 50, y = 50;
  let dx = 3, dy = 3; // Speed in pixels per frame

  function animate() {
    const width = window.innerWidth - bouncer.offsetWidth;
    const height = window.innerHeight - bouncer.offsetHeight;

    x += dx;
    y += dy;

    if (x <= 0 || x >= width) dx = -dx;
    if (y <= 0 || y >= height) dy = -dy;

    bouncer.style.left = x + "px";
    bouncer.style.top = y + "px";

    requestAnimationFrame(animate);
  }

  animate();
</script>
