 <template>
  <section class="container gallery-page">
    <div class="gallery-heading">
      <p class="eyebrow">A COLLECTION OF MOMENTS</p>
      <h1>Through the<br /><em>lens.</em></h1>
      <p>Every image is an opportunity to pause, observe, and discover something worth remembering.</p>
    </div>

    <div class="gallery">
      <figure>
        <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=900&q=85" alt="Mountain scenery reflected in a lake" />
        <figcaption><b>01 — STILLNESS</b><span>Landscape / Nature</span></figcaption>
      </figure>

      <figure>
        <img src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=900&q=85" alt="Sunrise with warm golden light" />
        <figcaption><b>02 — FIRST LIGHT</b><span>Light / Atmosphere</span></figcaption>
      </figure>

      <figure>
        <img src="https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&fit=crop&w=900&q=85" alt="Night sky with stars" />
        <figcaption><b>03 — AFTER HOURS</b><span>Night / Sky</span></figcaption>
      </figure>

      <figure>
        <img src="https://images.unsplash.com/photo-1472214103451-9374bd1c798e?auto=format&fit=crop&w=900&q=85" alt="Green forest landscape" />
        <figcaption><b>04 — THE QUIET</b><span>Nature / Colour</span></figcaption>
      </figure>

      <figure>
        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=85" alt="Outdoor landscape under an open sky" />
        <figcaption><b>05 — OPEN SPACE</b><span>Travel / Landscape</span></figcaption>
      </figure>

      <figure>
        <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=900&q=85" alt="Sunlight passing through a forest" />
        <figcaption><b>06 — INTO THE WOODS</b><span>Texture / Nature</span></figcaption>
      </figure>
    </div>

    <div class="gallery-note">
      <p class="eyebrow">LOOK AGAIN</p>
      <h2>Beauty often hides in the details.</h2>
      <p>Photography encourages us to slow down and pay attention to places, patterns, light, and moments we might otherwise overlook.</p>
    </div>
  </section>
</template>

<style scoped>
.gallery-page {
  padding-top: 75px;
  padding-bottom: 80px;
}

.gallery-heading h1 {
  font-size: clamp(55px, 7vw, 90px);
  line-height: 1;
  margin: 20px 0;
}

.gallery-heading h1 em {
  color: var(--orange);
}

.gallery-heading > p:last-child {
  color: var(--muted);
  line-height: 1.8;
  max-width: 470px;
}

.gallery {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 35px 25px;
  margin-top: 55px;
}

figure {
  margin: 0;
}

figure img {
  width: 100%;
  height: 390px;
  object-fit: cover;
}

figcaption {
  display: flex;
  justify-content: space-between;
  padding-top: 14px;
  font-size: 10px;
  letter-spacing: 1px;
  gap: 12px;
}

figcaption span {
  color: var(--muted);
}

.gallery-note {
  margin-top: 90px;
  text-align: center;
  border-top: 1px solid var(--line);
  padding-top: 55px;
}

.gallery-note h2 {
  font-size: 40px;
}

.gallery-note p:last-child {
  max-width: 550px;
  margin: auto;
  color: var(--muted);
  line-height: 1.8;
}

@media(max-width:600px) {
  .gallery {
    grid-template-columns: 1fr;
  }

  figure img {
    height: 320px;
  }

  figcaption {
    flex-direction: column;
  }
}
</style>