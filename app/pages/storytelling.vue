 <script setup>
definePageMeta({ layout: 'journal' })
</script>

<template>
  <div class="article">
    <p class="eyebrow">03 / THE PURPOSE</p>
    <h1>Visual<br /><em>storytelling.</em></h1>
    <p class="lead">A photograph can communicate an entire experience without using a single word. The strongest images make us feel something and invite us to imagine what happened.</p>

    <img class="article-image" src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1200&q=85" alt="A landscape that invites the viewer into a story" />

    <h2>More than a subject</h2>
    <p>Visual storytelling is about the meaning behind an image. A photograph of an empty chair might suggest absence, waiting, or memory. A crowded street might communicate energy, movement, or community. The subject matters, but the context and choices made by the photographer shape how the image is understood.</p>

    <h3>Build a narrative</h3>
    <p>A story can develop through a series of photographs. Start with an establishing image that introduces a place or situation. Follow it with photographs that reveal details, people, actions, or changes. Finish with an image that gives the viewer a sense of conclusion—or leaves them with a question.</p>

    <h3>Details matter</h3>
    <p>Close-up images of objects, textures, hands, signs, or small details can add information and emotion to a larger story. These photographs help the viewer understand the atmosphere and experience of a place.</p>

    <h2>Think about the viewer</h2>
    <p>Ask yourself what you want someone to notice first, what information they need, and what emotion you hope the image creates. Consider the framing, perspective, colour, light, and timing. Each choice can influence the interpretation of your photograph.</p>

    <div class="story-exercise">
      <p class="eyebrow">YOUR NEXT PROJECT</p>
      <h3>Tell a story in five photographs.</h3>
      <ol>
        <li>Introduce the setting.</li>
        <li>Show the main subject.</li>
        <li>Capture an important detail.</li>
        <li>Show a change or moment of action.</li>
        <li>End with a photograph that leaves an impression.</li>
      </ol>
    </div>

    <h2>Keep observing</h2>
    <p>Storytelling begins before you raise your camera. Notice the people, places, objects, and moments around you. Give yourself time to observe, and think about how a photograph can turn an ordinary experience into something worth sharing.</p>

    <NuxtLink to="/gallery" class="next">RETURN TO THE GALLERY →</NuxtLink>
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
.story-exercise { background: #eae6dd; padding: 30px; margin: 35px 0; }
.story-exercise h3 { margin-top: 15px; }
.story-exercise ol { line-height: 2.2; padding-left: 20px; color: #5e5b55; }
.next { display: inline-block; border-top: 1px solid var(--line); margin-top: 40px; padding-top: 20px; font-size: 12px; font-weight: bold; }
.next:hover { color: var(--orange); }
@media(max-width:600px) { .article-image { height: 280px; } }
</style>