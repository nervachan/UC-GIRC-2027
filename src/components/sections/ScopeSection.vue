<script setup lang="ts">
interface Domain {
  number: number
  title: string
  description: string
  icon: string
}

const strokeAttrs =
  'fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"'

const domains: Domain[] = [
  {
    number: 1,
    title: 'Innovation, Smart Systems, AI, and Data Science',
    description: 'AI/ML, analytics, robotics, IoT, quantum computing, software engineering, and emerging technologies.',
    icon: `<svg viewBox="0 0 24 24" ${strokeAttrs}><rect x="6" y="6" width="12" height="12" rx="2"/><rect x="9" y="9" width="6" height="6"/><path d="M9 2v4M15 2v4M9 18v4M15 18v4M2 9h4M2 15h4M18 9h4M18 15h4"/><circle cx="12" cy="12" r="1"/></svg>`,
  },
  {
    number: 2,
    title: 'Natural Hazards, Climate, Environment, and Resilience',
    description: 'Disaster risk, GIS, seismology, remote sensing, disaster reduction, and climate adaptation.',
    icon: `<svg viewBox="0 0 24 24" ${strokeAttrs}><circle cx="12" cy="12" r="9"/><path d="M12 3v18M3 12h18"/><path d="M7 7l10 10M17 7l-3 5-7 5"/></svg>`,
  },
  {
    number: 3,
    title: 'Health, Well-being, and Public Safety',
    description: 'Nursing, allied health, mental health, geriatric care, epidemiology, forensic, and emergency preparedness.',
    icon: `<svg viewBox="0 0 24 24" ${strokeAttrs}><path d="M22 12h-4l-3 9L9 3l-3 9H2"/><circle cx="17" cy="5" r="3"/></svg>`,
  },
  {
    number: 4,
    title: 'Education, Humanities, Arts, and Sciences',
    description: 'Teaching and learning, culture, indigenous knowledge, communication, law, justice, ethics and public policy.',
    icon: `<svg viewBox="0 0 24 24" ${strokeAttrs}><path d="M22 10L12 5 2 10l10 5 10-5z"/><path d="M6 12v5c0 1 2.7 2.5 6 2.5s6-1.5 6-2.5v-5"/><path d="M22 10v6"/></svg>`,
  },
  {
    number: 5,
    title: 'Business, Entrepreneurship, Tourism, and Hospitality Management',
    description: 'Accounting, finance, enterprise, hospitality, tourism, sustainable management, and commercialization.',
    icon: `<svg viewBox="0 0 24 24" ${strokeAttrs}><rect x="3" y="10" width="18" height="11" rx="1"/><path d="M3 15h18M8 10V7h8v3M12 15v6"/><circle cx="12" cy="18" r="1"/></svg>`,
  },
  {
    number: 6,
    title: 'Sustainable Communities, Built Environment, and Design',
    description: 'Engineering, architecture, fine arts, resilient infrastructure, renewable energy, planning, and inclusive design.',
    icon: `<svg viewBox="0 0 24 24" ${strokeAttrs}><path d="M3 21V10l9-7 9 7v11"/><path d="M7 21v-7h10v7M7 14h10M12 3v18"/></svg>`,
  },
]
</script>

<template>
  <section id="scope" class="section scope">
    <div class="container">
      <div class="section-header section-header--center">
        <p class="eyebrow" v-reveal>Conference Scope</p>
        <h2 class="section-title" v-reveal="{ delay: 80 }">Inclusive of every discipline</h2>
        <p class="section-lead" v-reveal="{ delay: 140 }">
          Open to all UC colleges and interdisciplinary research domains — from deep technology to
          community and culture.
        </p>
      </div>

      <ul class="domain-grid">
        <li
          v-for="(domain, i) in domains"
          :key="domain.title"
          class="domain-card"
          v-reveal="{ delay: (i % 3) * 80 }"
        >
          <span class="domain-icon" v-html="domain.icon" aria-hidden="true"></span>
          <div class="domain-copy">
            <p class="domain-title"><span class="domain-number">{{ domain.number }}.</span> {{ domain.title }}</p>
            <p class="domain-description">{{ domain.description }}</p>
          </div>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.domain-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.domain-card {
  display: flex;
  align-items: flex-start;
  gap: 0.9rem;
  min-height: 170px;
  padding: 1.35rem 1.25rem;
  border-radius: var(--radius-md);
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow-xs);
  transition:
    transform 0.28s ease,
    box-shadow 0.28s ease,
    border-color 0.28s ease;
}

.domain-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-soft);
  border-color: var(--border-strong);
}

.domain-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 58px;
  width: 58px;
  height: 58px;
  border-radius: 50%;
  background: var(--brand-forest);
  color: #ffffff;
  box-shadow: 0 0 0 5px rgba(43, 80, 43, 0.08);
}

.domain-icon :deep(svg) {
  width: 34px;
  height: 34px;
}

.domain-copy {
  min-width: 0;
}

.domain-number {
  color: var(--brand-forest);
}

.domain-title {
  font-family: var(--font-sans);
  font-size: 0.86rem;
  font-weight: 700;
  color: var(--brand-forest);
  line-height: 1.35;
}

.domain-description {
  margin-top: 0.45rem;
  font-size: 0.74rem;
  line-height: 1.55;
  color: var(--text-muted);
}

@media (max-width: 900px) {
  .domain-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .domain-grid {
    grid-template-columns: 1fr;
  }
}
</style>
