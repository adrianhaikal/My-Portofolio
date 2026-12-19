<script setup>
const education = {
  institution: 'Universitas Paramadina',
  institutionEn: 'Paramadina University',
  major: 'Informatika',
  majorEn: 'Informatics',
  degree: "Bachelor's Degree (S1)",
  status: 'Currently Studying',
  academicFocus: [
    'Software Engineering',
    'Web Development',
    'Database Management Systems',
    'Computer Networks',
    'Machine Learning',
    'Internet of Things (IoT)',
    'Information Systems',
  ],
};

const experience = {
  company: 'PT. Samindo Electronics',
  position: 'Warehouse Operator',
  period: 'October 2024 – October 2026',
  employmentType: 'Full-time',
  industry: 'Electronics Manufacturing',
  responsibilities: [
    'Warehouse operational activities.',
    'Inventory handling and stock management.',
    'Material receiving and distribution.',
    'Operational documentation and data accuracy.',
    'Coordination with related operational teams.',
    'Following workplace procedures and operational standards.',
  ],
  transferableSkills: [
    'Attention to Detail',
    'Problem Solving',
    'Time Management',
    'Team Collaboration',
    'Operational Efficiency',
    'Responsibility',
    'Adaptability',
    'Systematic Thinking',
  ],
};
</script>

<template>
  <section id="pendidikan-pengalaman" class="section education-section" aria-labelledby="judul-pendidikan-pengalaman">
    <div class="container">
      <div class="section-heading reveal">
        <span class="section-num">02.</span>
        <h2 id="judul-pendidikan-pengalaman" class="section-title">Education &amp; Experience</h2>
        <div class="section-line"></div>
      </div>

      <p class="education-intro reveal" style="--delay:.1s">
        Perjalanan akademik dan profesional yang membentuk cara saya belajar,
        bekerja secara sistematis, dan berkembang di bidang teknologi informasi.
      </p>

      <div class="journey-grid">
        <article class="project-card journey-card reveal" style="--delay:.15s">
          <div class="project-top">
            <i class="fa-solid fa-graduation-cap project-folder" aria-hidden="true"></i>
            <span class="status-badge">
              <span aria-hidden="true"></span>
              {{ education.status }}
            </span>
          </div>

          <p class="card-eyebrow">Education</p>
          <h3 class="project-title">{{ education.institution }}</h3>
          <p class="project-desc institution-en">{{ education.institutionEn }}</p>

          <div class="detail-list">
            <div class="detail-row">
              <i class="fa-solid fa-book-open" aria-hidden="true"></i>
              <div>
                <span>Major</span>
                <strong>{{ education.major }} · {{ education.majorEn }}</strong>
              </div>
            </div>

            <div class="detail-row">
              <i class="fa-solid fa-award" aria-hidden="true"></i>
              <div>
                <span>Degree</span>
                <strong>{{ education.degree }}</strong>
              </div>
            </div>
          </div>

          <div class="focus-block">
            <h4>Academic Focus</h4>
            <ul class="project-tech" aria-label="Bidang akademik">
              <li v-for="focus in education.academicFocus" :key="focus" class="tech-item">
                {{ focus }}
              </li>
            </ul>
          </div>
        </article>

        <article class="project-card journey-card reveal" style="--delay:.25s">
          <div class="project-top">
            <i class="fa-solid fa-briefcase project-folder" aria-hidden="true"></i>
            <span class="employment-badge">{{ experience.employmentType }}</span>
          </div>

          <p class="card-eyebrow">Professional Experience</p>
          <h3 class="project-title">{{ experience.position }}</h3>
          <p class="project-desc institution-en">{{ experience.company }}</p>

          <div class="meta-row">
            <span><i class="fa-regular fa-calendar" aria-hidden="true"></i>{{ experience.period }}</span>
            <span><i class="fa-solid fa-industry" aria-hidden="true"></i>{{ experience.industry }}</span>
          </div>

          <div class="responsibility-block">
            <h4>Operational Responsibilities</h4>
            <ul>
              <li v-for="responsibility in experience.responsibilities" :key="responsibility">
                {{ responsibility }}
              </li>
            </ul>
          </div>

          <div class="focus-block">
            <h4>Transferable Skills</h4>
            <ul class="project-tech" aria-label="Kemampuan yang dapat ditransfer">
              <li v-for="skill in experience.transferableSkills" :key="skill" class="tech-item">
                {{ skill }}
              </li>
            </ul>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.education-section {
  background: var(--bg);
}

.education-intro {
  max-width: 680px;
  color: var(--text-dim);
  font-size: 1.0625rem;
  line-height: 1.8;
  margin: -1.75rem 0 3rem;
}

.journey-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.75rem;
  align-items: start;
}

.journey-card {
  min-width: 0;
  align-self: start;
}

.card-eyebrow {
  color: var(--accent);
  font-family: var(--font-mono);
  font-size: .75rem;
  text-transform: uppercase;
  letter-spacing: .08em;
  margin-bottom: .5rem;
}

.institution-en {
  flex-grow: 0;
  margin-top: -.35rem;
}

.status-badge,
.employment-badge {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  gap: .45rem;
  color: var(--accent);
  background: var(--accent-dim);
  border: 1px solid color-mix(in srgb, var(--accent) 25%, transparent);
  border-radius: 999px;
  padding: .35rem .7rem;
  font-family: var(--font-mono);
  font-size: .68rem;
  white-space: nowrap;
}

.status-badge span {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--accent);
}

.detail-list {
  border-top: 1px solid var(--border);
}

.detail-row {
  display: flex;
  align-items: flex-start;
  gap: .85rem;
  padding: .9rem 0;
  border-bottom: 1px solid var(--border);
}

.detail-row i {
  color: var(--accent);
  width: 1.15rem;
  margin-top: .2rem;
}

.detail-row div {
  display: grid;
  gap: .1rem;
}

.detail-row span {
  color: var(--text-dim);
  font-size: .75rem;
  text-transform: uppercase;
  letter-spacing: .06em;
}

.detail-row strong {
  color: var(--text);
  font-size: .94rem;
  font-weight: 600;
}

.focus-block,
.responsibility-block {
  margin-top: 1.5rem;
}

.focus-block h4,
.responsibility-block h4 {
  color: var(--heading);
  font-family: var(--font-head);
  font-size: .9rem;
  margin-bottom: .85rem;
}

.meta-row {
  display: flex;
  flex-wrap: wrap;
  gap: .65rem 1.25rem;
  padding: .9rem 0;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  color: var(--text-dim);
  font-size: .82rem;
}

.meta-row span {
  display: inline-flex;
  align-items: center;
  gap: .45rem;
}

.meta-row i {
  color: var(--accent);
}

.responsibility-block ul {
  display: grid;
  gap: .65rem;
  list-style: none;
}

.responsibility-block li {
  position: relative;
  color: var(--text);
  font-size: .9rem;
  line-height: 1.6;
  padding-left: 1.15rem;
}

.responsibility-block li::before {
  content: '';
  position: absolute;
  left: 0;
  top: .65rem;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--accent);
}

@media (max-width: 900px) {
  .journey-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .education-intro {
    margin-top: -1.25rem;
  }

  .journey-card {
    padding: 1.35rem;
  }

  .status-badge,
  .employment-badge {
    white-space: normal;
  }
}
</style>
