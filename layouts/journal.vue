 <template>
  <div class="journal-layout">
    <div class="journal-top container">
      <NuxtLink to="/" class="back">← BACK TO FRAME / FOCUS</NuxtLink>
      <span>FIELD NOTES / PHOTOGRAPHY</span>
    </div>

    <div class="container journal-grid">
      <aside>
        <p class="eyebrow">THE JOURNAL</p>
        <h3>Learning to see.</h3>
        <p>Ideas, techniques, and observations for curious photographers.</p>
        <div class="aside-links">
          <NuxtLink to="/basics">01 — The Basics</NuxtLink>
          <NuxtLink to="/lighting">02 — Light</NuxtLink>
          <NuxtLink to="/storytelling">03 — Storytelling</NuxtLink>
        </div>
      </aside>

      <article>
        <slot />
      </article>
    </div>
  </div>
</template>

<style scoped>
.journal-layout {
  min-height: 70vh;
}

.journal-top {
  display: flex;
  justify-content: space-between;
  padding: 28px 0;
  border-bottom: 1px solid var(--line);
  font-size: 10px;
  letter-spacing: 1.5px;
  color: var(--muted);
}

.back:hover {
  color: var(--orange);
}

.journal-grid {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 65px;
  padding-top: 65px;
  padding-bottom: 90px;
}

aside {
  position: sticky;
  top: 30px;
  align-self: start;
}

aside h3 {
  font-size: 26px;
  margin: 12px 0;
}

aside > p:not(.eyebrow) {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.8;
}

.aside-links {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin-top: 35px;
  font-size: 12px;
}

.aside-links a:hover {
  color: var(--orange);
}

article {
  max-width: 750px;
}

@media(max-width: 700px) {
  .journal-grid {
    grid-template-columns: 1fr;
    gap: 35px;
    padding-top: 40px;
  }

  aside {
    position: static;
  }

  .aside-links {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .journal-top {
    gap: 12px;
    flex-wrap: wrap;
  }
}
</style>