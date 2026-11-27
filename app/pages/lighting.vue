 <script setup>
definePageMeta({ layout: 'journal' })
</script>

<template>
  <div class="article">
    <p class="eyebrow">02 / THE ELEMENT</p>
    <h1>Working with<br /><em>light.</em></h1>
    <p class="lead">Light is one of photography's most powerful tools. It can transform an ordinary scene into something emotional, dramatic, or beautiful.</p>

    <img class="article-image" src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=1200&q=85" alt="Warm sunlight over a landscape at sunrise" />

    <h2>Notice the quality of light</h2>
    <p>Light changes throughout the day. Direct midday sunlight can produce strong contrast and sharp shadows, while cloudy conditions create softer and more even illumination. Learning to recognize these differences helps you choose the right moment to photograph.</p>

    <h3>Golden hour</h3>
    <p>The period shortly after sunrise and before sunset is often called golden hour. The sunlight is warmer and arrives at a lower angle, creating long shadows and a softer appearance. This light can add warmth and atmosphere to portraits, landscapes, and everyday scenes.</p>

    <h3>Hard and soft light</h3>
    <p>Hard light creates distinct shadows and bright highlights. Soft light spreads more evenly across a subject, reducing harsh contrast. A cloudy sky, shaded area, or window with indirect light can act as a large soft light source.</p>

    <h2>Use shadows creatively</h2>
    <p>Shadows are not simply areas where light is missing. They can add texture, shape, mystery, and depth. Look for patterns created by buildings, trees, window frames, and objects. Including shadows in your composition can make an image feel more graphic or dramatic.</p>

    <div class="tip">
      <span class="eyebrow">FIELD EXERCISE</span>
      <h3>Photograph the same subject three times.</h3>
      <p>Try photographing it in direct sunlight, open shade, and near a window. Compare how the light changes the mood, colour, texture, and shadows.</p>
    </div>

    <h2>Light creates atmosphere</h2>
    <p>Before adjusting your camera, take a moment to observe where the light comes from, how strong it is, and what it touches. The direction and quality of light can be just as important as the subject itself.</p>

    <NuxtLink to="/gallery" class="next">NEXT: THE PHOTO GALLERY →</NuxtLink>
  </div>
</template>

<style scoped>
.article h1 { font-size: clamp(45px, 6vw, 75px); line-height: 1.05; margin: 20px 0; }
.article h1 em { color: var(--orange); }
.lead { font-size: 19px; line-height: 1.8; color: var(--muted); }
.article-image { width: 100%; height: 400px; object-fit: cover; margin: 35px 0; }
.article h2 { font-size: 34px; margin-top: 45px; }
.article h3 { font-size: 23px; margin-top: 28px; }
.article p { font-size: 15px; line-height: 1.9; color: #5e5b55; }
.tip { background: #eae6dd; padding: 28px; margin: 35px 0; }
.tip h3 { margin-top: 15px; }
.next { display: inline-block; border-top: 1px solid var(--line); margin-top: 40px; padding-top: 20px; font-size: 12px; font-weight: bold; }
.next:hover { color: var(--orange); }
@media(max-width:600px) { .article-image { height: 280px; } }
</style>