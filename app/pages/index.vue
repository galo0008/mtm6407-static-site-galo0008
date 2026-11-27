 <template>
  <div>
    <section class="hero container">
      <div class="hero-copy">
        <p class="eyebrow">AN EXPLORATION OF PHOTOGRAPHY</p>
        <h1>Learn to see<br />the <em>extraordinary</em><br />in the ordinary.</h1>
        <p class="intro">
          Photography is more than pressing a button. It is about noticing light,
          finding perspective, and capturing moments that tell a story.
        </p>
        <NuxtLink to="/basics" class="btn">EXPLORE PHOTOGRAPHY →</NuxtLink>
      </div>

      <div class="hero-image">
        <img
          src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=1200&q=85"
          alt="Camera on a photographer's desk"
        />
        <span class="image-label">01 / THE ART OF OBSERVATION</span>
      </div>
    </section>

    <section class="section featured">
      <div class="container">
        <div class="section-heading">
          <div>
            <p class="eyebrow">START HERE</p>
            <h2>Explore the craft.</h2>
          </div>
          <p>Small lessons that change the way you look at the world.</p>
        </div>

        <div class="cards">
          <NuxtLink to="/basics" class="card">
            <img src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=700&q=80" alt="Camera and photography equipment" />
            <span>01 — THE FOUNDATION</span>
            <h3>Photography Basics</h3>
            <p>Understand composition, exposure, and how to make intentional photographs.</p>
            <b>READ THE GUIDE →</b>
          </NuxtLink>

          <NuxtLink to="/lighting" class="card">
            <img src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=700&q=80" alt="Golden sunlight over a landscape" />
            <span>02 — THE ELEMENT</span>
            <h3>Working with Light</h3>
            <p>Discover how light shapes mood, depth, texture, and atmosphere.</p>
            <b>READ THE GUIDE →</b>
          </NuxtLink>

          <NuxtLink to="/storytelling" class="card">
            <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=700&q=80" alt="Mountain landscape photograph" />
            <span>03 — THE PURPOSE</span>
            <h3>Visual Storytelling</h3>
            <p>Use photographs to communicate feelings, ideas, and experiences.</p>
            <b>READ THE GUIDE →</b>
          </NuxtLink>
        </div>
      </div>
    </section>

    <section class="quote container">
      <p class="eyebrow">A DIFFERENT PERSPECTIVE</p>
      <h2>“The camera is an instrument that teaches people how to see without a camera.”</h2>
      <span>— DOROTHEA LANGE</span>
    </section>
  </div>
</template>

<style scoped>
.hero {
  display: grid;
  grid-template-columns: 1fr 1.05fr;
  align-items: center;
  gap: 55px;
  padding-top: 65px;
  padding-bottom: 65px;
}

.hero h1 {
  font-size: clamp(42px, 5.5vw, 76px);
  line-height: 1.08;
  letter-spacing: -2px;
  margin: 22px 0;
}

.hero h1 em {
  color: var(--orange);
}

.intro {
  max-width: 430px;
  color: var(--muted);
  line-height: 1.8;
  font-size: 15px;
  margin-bottom: 30px;
}

.hero-image {
  position: relative;
}

.hero-image img {
  width: 100%;
  height: 510px;
  object-fit: cover;
}

.image-label {
  position: absolute;
  bottom: 15px;
  left: 15px;
  color: white;
  font-size: 10px;
  letter-spacing: 1.5px;
}

.featured {
  background: #eae6dd;
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 35px;
  gap: 25px;
}

.section-heading h2 {
  font-size: 42px;
  margin: 10px 0 0;
}

.section-heading > p {
  max-width: 330px;
  color: var(--muted);
  line-height: 1.7;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.card img {
  width: 100%;
  height: 245px;
  object-fit: cover;
  margin-bottom: 20px;
  transition: .3s;
}

.card:hover img {
  transform: scale(1.02);
}

.card span,
.card b {
  font-size: 10px;
  letter-spacing: 1.5px;
  color: var(--orange);
}

.card h3 {
  font-size: 26px;
  margin: 12px 0;
}

.card p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.7;
  min-height: 65px;
}

.card b {
  display: inline-block;
  margin-top: 10px;
}

.quote {
  text-align: center;
  padding-top: 100px;
  padding-bottom: 100px;
  max-width: 850px;
}

.quote h2 {
  font-size: clamp(30px, 4vw, 52px);
  line-height: 1.3;
  margin: 25px 0;
}

.quote > span {
  color: var(--muted);
  font-size: 11px;
  letter-spacing: 2px;
}

@media(max-width: 750px) {
  .hero {
    grid-template-columns: 1fr;
    gap: 35px;
    padding-top: 40px;
  }

  .hero-image img {
    height: 360px;
  }

  .section-heading {
    display: block;
  }

  .cards {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .card p {
    min-height: 0;
  }
}
</style>