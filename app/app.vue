<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap');

:root {
  --cream: #f5f2eb;
  --ink: #20201e;
  --muted: #77756f;
  --orange: #d96c3b;
  --line: #dedbd3;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--cream);
  color: var(--ink);
  font-family: 'DM Sans', sans-serif;
}

a {
  color: inherit;
  text-decoration: none;
}

img {
  display: block;
  max-width: 100%;
}

h1, h2, h3 {
  font-family: 'Playfair Display', serif;
  font-weight: 500;
}

button {
  font: inherit;
}

.container {
  width: min(1180px, 90%);
  margin: auto;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 11px;
  font-weight: 700;
  color: var(--orange);
}

.btn {
  display: inline-block;
  background: var(--ink);
  color: white;
  padding: 14px 22px;
  border-radius: 3px;
  font-size: 13px;
  transition: .2s;
}

.btn:hover {
  background: var(--orange);
  transform: translateY(-2px);
}

.section {
  padding: 85px 0;
}

@media (max-width: 700px) {
  .section {
    padding: 55px 0;
  }
}
</style>