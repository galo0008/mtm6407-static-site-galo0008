 <script setup>
definePageMeta({ layout: 'journal' })
</script>

<template>
  <div class="article">
    <p class="eyebrow">01 / THE FOUNDATION</p>
    <h1>Photography<br /><em>basics.</em></h1>
    <p class="lead">Every photograph begins with a decision: what do you want people to notice?</p>

    <img class="article-image" src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=1200&q=85" alt="Camera ready for photography" />

    <h2>Understanding composition</h2>
    <p>Composition is the way elements are arranged within a photograph. A strong composition helps guide the viewer's eye and gives the image a sense of balance and purpose. Before taking a photograph, pay attention to what is inside your frame and what could be removed.</p>

    <h3>The rule of thirds</h3>
    <p>Imagine dividing your frame into nine equal sections using two horizontal and two vertical lines. Placing your subject near these lines or their intersections can create a more balanced and engaging image. It is a useful starting point, although breaking the rule can also create interesting results.</p>

    <h3>Leading lines</h3>
    <p>Roads, fences, shadows, staircases, and architecture can form lines that guide the viewer through an image. Leading lines create movement and can direct attention toward the main subject or deeper into the scene.</p>

    <h2>The exposure triangle</h2>
    <p>Exposure determines how bright or dark your photograph appears. Three camera settings work together to control exposure:</p>

    <div class="info-grid">
      <div><b>Aperture</b><p>Controls how much light enters the lens. It also affects depth of field, or how much of the scene appears in focus.</p></div>
      <div><b>Shutter speed</b><p>Controls how long the sensor is exposed to light. Faster speeds freeze movement, while slower speeds can show motion.</p></div>
      <div><b>ISO</b><p>Controls the sensor's sensitivity to light. Higher ISO helps in darker situations but may introduce image noise.</p></div>
    </div>

    <h2>Practice with intention</h2>
    <p>Instead of taking dozens of random pictures, choose one subject and photograph it from different angles. Try changing your distance, framing, and camera settings. Reviewing your results helps you understand which choices made the strongest image.</p>

    <NuxtLink to="/lighting" class="next">NEXT: WORKING WITH LIGHT →</NuxtLink>
  </div>
</template>

<style scoped>
.article h1 { font-size: clamp(45px, 6vw, 75px); line-height: 1.05; margin: 20px 0; }
.article h1 em { color: var(--orange); }
.lead { font-size: 19px; line-height: 1.8; color: var(--muted); max-width: 650px; }
.article-image { width: 100%; height: 400px; object-fit: cover; margin: 35px 0; }
.article h2 { font-size: 34px; margin-top: 45px; }
.article h3 { font-size: 23px; margin-top: 28px; }
.article p { font-size: 15px; line-height: 1.9; color: #5e5b55; }
.info-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin: 30px 0; }
.info-grid div { padding: 22px; background: #eae6dd; }
.info-grid b { color: var(--orange); }
.info-grid p { font-size: 13px; }
.next { display: inline-block; border-top: 1px solid var(--line); margin-top: 40px; padding-top: 20px; font-size: 12px; font-weight: bold; }
.next:hover { color: var(--orange); }
@media(max-width:600px) { .article-image { height: 280px; } .info-grid { grid-template-columns: 1fr; } }
</style>