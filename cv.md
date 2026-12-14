---
layout: default
title: CV
permalink: /cv/
---

# CV
{: .page-title}

## Research Positions

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Leverhulme & Isaac Newton Trust Early Career Fellow</span>
    <span class="cv-entry-date">Sept 2024 – Present</span>
  </div>
  <div class="cv-entry-detail">Institute of Astronomy & Kavli Institute for Cosmology, University of Cambridge</div>
  <div class="cv-entry-description">The local environments of supernova siblings using photometric data from HST, JWST, and archival data. Postdoctoral Affiliate at Newnham College since Oct 2025.</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Postdoctoral Research Fellow</span>
    <span class="cv-entry-date">Sept 2021 – Aug 2024</span>
  </div>
  <div class="cv-entry-detail">Institute of Cosmology and Gravitation, University of Portsmouth</div>
  <div class="cv-entry-description">Electromagnetic follow-up of gravitational-wave events with the GOTO collaboration. Supernova environments and citizen science.</div>
</div>

## Education

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">PhD Physics – Astronomy</span>
    <span class="cv-entry-date">Oct 2017 – Sept 2021</span>
  </div>
  <div class="cv-entry-detail">University of Southampton · Supervisor: Professor Mark Sullivan</div>
  <div class="cv-entry-description">The Effect of Environment on Type Ia Supernovae in the Dark Energy Survey</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">MSc Astrophysics</span>
    <span class="cv-entry-date">Sept 2016 – Sept 2017</span>
  </div>
  <div class="cv-entry-detail">University College London · Distinction</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">BSc Physics (Hons)</span>
    <span class="cv-entry-date">Sept 2012 – Jun 2015</span>
  </div>
  <div class="cv-entry-detail">University of Surrey · Upper Second Class Honours (2.1)</div>
</div>

## Grants & Fellowships

To date, I have raised **>£200,000** in fellowships and grants.

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Leverhulme Trust & Isaac Newton Trust Early Career Fellowship</span>
    <span class="cv-entry-date">2024 – Present</span>
  </div>
  <div class="cv-entry-detail"><em>The Local Environments of Supernova Siblings</em>, awarded >£130,000</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">UKRI Future Leaders Fellowship Public Engagement Award</span>
    <span class="cv-entry-date">Jun 2025</span>
  </div>
  <div class="cv-entry-detail"><em>Kilonova Seekers</em>, awarded £10,000</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">KICC Workshop 2025</span>
    <span class="cv-entry-date">Jun 2025</span>
  </div>
  <div class="cv-entry-detail"><em>Cosmic Lighthouses</em>, awarded £11,000</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">IoA Women's Network Grant</span>
    <span class="cv-entry-date">Mar 2025</span>
  </div>
  <div class="cv-entry-detail">Awarded £2,600 for International Women's Day outreach and departmental event</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Hubble Space Telescope Grant (PI)</span>
    <span class="cv-entry-date">2022 – 2023</span>
  </div>
  <div class="cv-entry-detail"><em>Local Environments of Low-redshift Type Ia Supernova Siblings</em>, awarded $56,000</div>
</div>

## Observational Programs

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">PI: Liverpool Telescope, Semester 2027A, PL27A14</span>
    <span class="cv-entry-date">2027</span>
  </div>
  <div class="cv-entry-detail">Classifying and following SN Ia siblings in known SN Ia hosts. Awarded 41 hours (9% of the semester's allocated time).</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">PI: Liverpool Telescope, Reactive Time, PQ26B01</span>
    <span class="cv-entry-date">2026</span>
  </div>
  <div class="cv-entry-detail">Six SPRAT spectra of SN 2026aaiv, a Type Ia sibling of SN 2025rbs in NGC 7331, for the first progenitor constraints on a sibling pair. Awarded 70 minutes.</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Co-PI: Las Cumbres Observatory, Global Sky Partners</span>
    <span class="cv-entry-date">2024 – 2025</span>
  </div>
  <div class="cv-entry-detail">Kilonova Seekers – LCO: STAR. Awarded 15 hours.</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">PI: Hubble Space Telescope, Cycle 30, SNAP-17194</span>
    <span class="cv-entry-date">2022 – 2023</span>
  </div>
  <div class="cv-entry-detail">Local Environments of Low-redshift Type Ia Supernova Siblings. Awarded 32 orbits.</div>
</div>

**+88 hours** as Co-Investigator across Gemini, WEAVE, LCO, and the Liverpool Telescope.

## Conference Presentations & Seminars

{% assign now = 'now' | date: '%s' | plus: 0 %}{% assign invited_done = 0 %}{% for t in site.data.conference_talks.invited %}{% assign ts = t.date | date: '%s' | plus: 0 %}{% if ts <= now %}{% assign invited_done = invited_done | plus: 1 %}{% endif %}{% endfor %}{% assign contributed_done = 0 %}{% for t in site.data.conference_talks.contributed %}{% assign ts = t.date | date: '%s' | plus: 0 %}{% if ts <= now %}{% assign contributed_done = contributed_done | plus: 1 %}{% endif %}{% endfor %}{% assign sorted = site.data.conference_talks.invited | sort: 'date' | reverse %}{% assign latest = sorted | first %}

**{{ invited_done }}** invited conference presentations or seminars. **{{ contributed_done }}** further contributed talks.

Most recent invited seminar: *{{ latest.title }}* —{% assign shown = 0 %}{% for t in sorted %}{% if t.title == latest.title %}{% if shown > 0 %},{% endif %} {{ t.venue | split: ', ' | last }} ({{ t.date | date: '%b %Y' }}){% assign shown = shown | plus: 1 %}{% endif %}{% endfor %}.

## Teaching

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">IoA Summer Intern Lecture</span>
    <span class="cv-entry-date">Jul 2025</span>
  </div>
  <div class="cv-entry-detail"><em>Candles in Context: How Galaxies Shape Supernova Cosmology</em></div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Teaching Assistant, University of Southampton</span>
    <span class="cv-entry-date">Feb 2018 – Feb 2021</span>
  </div>
  <div class="cv-entry-detail">Tutorials, problem classes, and coursework marking. Modules included Quantum Mechanics, Classical Mechanics, Programming and Data Analysis, Introduction to Astronomy, and Life in the Cosmos.</div>
</div>

## Supervision & Mentorship

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">MPhil Supervisor: S. te Boekhorst</span>
    <span class="cv-entry-date">Oct 2026 – Present</span>
  </div>
  <div class="cv-entry-detail">Institute of Astronomy, University of Cambridge</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Part III Project Co-Supervisor: D. Eaton</span>
    <span class="cv-entry-date">Oct 2026 – Present</span>
  </div>
  <div class="cv-entry-detail">Institute of Astronomy, University of Cambridge</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Summer Internship Supervisor: Z.S. Lee</span>
    <span class="cv-entry-date">Jul 2026 – Aug 2026</span>
  </div>
  <div class="cv-entry-detail">Institute of Astronomy, University of Cambridge</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">PhD Progression Assessor &amp; Examiner</span>
    <span class="cv-entry-date">Jul 2025 – Present</span>
  </div>
  <div class="cv-entry-detail">First-, second- and third-year progress reviews for four PhD students, Institute of Astronomy, University of Cambridge</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">MPhys Research Project Supervisor: S. Slepetis</span>
    <span class="cv-entry-date">Dec 2022 – May 2023</span>
  </div>
  <div class="cv-entry-detail">Institute of Cosmology and Gravitation, University of Portsmouth</div>
</div>

### Researcher Development

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Grants and Fellowships Applications Toolkit</span>
    <span class="cv-entry-date">Jul 2026</span>
  </div>
  <div class="cv-entry-detail">Faculty of Mathematics, University of Cambridge</div>
  <div class="cv-entry-description">Invited to co-lead a two-hour workshop for 30 PhD students and postdocs on funding routes, fellowship applications, proposal writing and panel interviews. Reviewed participants' one-page proposals and CVs.</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Postdoc Career Panel</span>
    <span class="cv-entry-date">Dec 2025</span>
  </div>
  <div class="cv-entry-detail">Institute of Astronomy, University of Cambridge</div>
  <div class="cv-entry-description">Invited panellist on securing fellowships, sharing experience of the application process with early-career researchers.</div>
</div>

## Organisation & Service

### Conference Organisation

Scientific organiser and session chair for 10 international conferences, including Cosmic Lighthouses (Cambridge, 2025), EAS Annual Meeting sessions (2020, 2023), and NAM sessions (2022, 2023). Invited session chair for 3 further conferences.

### Departmental & Institutional Roles

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">Kavli Visitor and Lecturer Committee Member</span>
    <span class="cv-entry-date">Dec 2025 – Present</span>
  </div>
  <div class="cv-entry-detail">University of Cambridge</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">IoA Women's Network Co-Chair</span>
    <span class="cv-entry-date">Jan 2025 – Dec 2025</span>
  </div>
  <div class="cv-entry-detail">University of Cambridge. Organised school and public outreach for International Women's Day, departmental event, and social media campaign.</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">IoA Summer Internship Committee Member</span>
    <span class="cv-entry-date">Nov 2024 – Oct 2025</span>
  </div>
  <div class="cv-entry-detail">University of Cambridge</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">ICG Transient Group Meeting Organiser</span>
    <span class="cv-entry-date">Sept 2021 – Aug 2024</span>
  </div>
  <div class="cv-entry-detail">University of Portsmouth. Founded and ran weekly meetings.</div>
</div>

<div class="cv-entry">
  <div class="cv-entry-header">
    <span class="cv-entry-title">ICG ED&I Committee Postdoctoral Representative</span>
    <span class="cv-entry-date">Sept 2021 – Aug 2024</span>
  </div>
  <div class="cv-entry-detail">University of Portsmouth</div>
</div>

### Professional Service

Journal Referee: *MNRAS, Nature Communications, ApJ* (since 2022). Telescope Proposal Reviewer: *HST, Liverpool Telescope, New Robotic Telescope* (since 2022). Grant/Fellowship Reviewer: *NASA, UKRI, ANR, Royal Astronomical Society* (since 2023).

## Collaborations & Memberships

[4MOST](https://www.4most.eu/) (TiDES member; Science Communication WG co-lead 2025–2026) · [Vera C. Rubin Observatory LSST](https://rubinobservatory.org/) · [GOTO](https://goto-observatory.org/) (Kilonova Seekers co-lead) · [Dark Energy Survey](https://www.darkenergysurvey.org/) · Fellow of the Royal Astronomical Society
