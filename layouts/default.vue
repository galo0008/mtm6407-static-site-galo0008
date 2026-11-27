 <template>
  <div>
    <header class="header">
      <div class="container nav">
        <NuxtLink to="/" class="logo">FRAME<span>/</span>FOCUS</NuxtLink>

        <nav>
          <NuxtLink to="/">Home</NuxtLink>
          <NuxtLink to="/basics">Basics</NuxtLink>
          <NuxtLink to="/lighting">Lighting</NuxtLink>
          <NuxtLink to="/gallery">Gallery</NuxtLink>
          <NuxtLink to="/storytelling">Stories</NuxtLink>
        </nav>

        <span class="nav-note">A PHOTOGRAPHY JOURNAL</span>
      </div>
    </header>

    <main>
      <slot />
    </main>

    <footer class="footer">
      <div class="container footer-content">
        <NuxtLink to="/" class="logo">FRAME<span>/</span>FOCUS</NuxtLink>
        <p>Look closer. See differently.</p>
        <p>© 2026 FRAME / FOCUS</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.header {
  border-bottom: 1px solid var(--line);
  padding: 22px 0;
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.logo {
  font-size: 19px;
  font-weight: 700;
  letter-spacing: -1px;
}

.logo span {
  color: var(--orange);
}

nav {
  display: flex;
  gap: 25px;
  font-size: 13px;
}

nav a {
  color: #68665f;
}

nav a:hover,
nav a.router-link-active {
  color: var(--orange);
}

.nav-note {
  font-size: 9px;
  letter-spacing: 1.5px;
  color: var(--muted);
}

.footer {
  border-top: 1px solid var(--line);
  padding: 30px 0;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  font-size: 12px;
  color: var(--muted);
}

@media(max-width: 800px) {
  .nav {
    flex-wrap: wrap;
  }

  nav {
    order: 3;
    width: 100%;
    overflow-x: auto;
    padding-top: 10px;
    gap: 20px;
  }

  nav a {
    white-space: nowrap;
  }

  .nav-note {
    display: none;
  }

  .footer-content {
    flex-direction: column;
    text-align: center;
  }
}
</style>