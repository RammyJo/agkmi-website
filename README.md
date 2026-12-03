# Advancing God's Kingdom Mission International Inc. (AGKMI) — Official Website & Digital Ministry HQ

A complete, zero-build static website and interactive **Digital Ministry Headquarters** tailored for **Advancing God's Kingdom Mission International Inc. (AGKMI)** in San Fernando City, La Union, led by **Rev. Dr. Roma Fe Villalon-Fonseca**.

## Quick Start
- Open `index.html` directly in any modern browser (Chrome, Edge, Firefox) — no build tools or Node.js required.
- Or deploy the entire folder directly to Cloudflare Pages, Netlify, GitHub Pages, or any web host.

## Pages Included (All 12 Recommended Features)
1. `index.html` — **Home**: Hero, 4 ministry pillars, live impact snapshot, featured programs, Ministry HQ callout, latest news.
2. `about.html` — **About Us**: Rev. Dr. Roma Fe Villalon-Fonseca, interchurch mission identity, Provincial Gov't of La Union CSO accreditation (Aug 30, 2022), headquarters info.
3. `programs.html` — **Programs**: Filterable catalog covering public school values formation, youth mentorship, parenting seminars, interchurch partnerships, community outreach, and LGU/DepEd collaboration.
4. `partners.html` — **Ministry Partners**: Churches, public schools, civic partners, and live school assignment table.
5. `impact.html` — **Impact Dashboard**: Dynamic KPIs, activity & municipality breakdown charts, and filterable field reports synced with Admin.
6. `news.html` — **News & Updates**: Searchable, category-filtered dispatches with article modal reader.
7. `media.html` — **Media Archives**: Photos, videos, and testimonies gallery with lightbox modal.
8. `resources.html` — **Teaching Resources**: Printable & downloadable facilitator guides in `assets/resources/`.
9. `volunteer.html` — **Volunteer Registration**: Interactive sign-up form for pastors, values facilitators, and youth mentors.
10. `donate.html` — **Donations**: Local PH (GCash/Maya/Bank placeholders) & international support tiers + interactive pledge logger.
11. `contact.html` — **Contact Us**: Partnership, school invitation, and speaking inquiry form + office details.
12. `admin.html` — **Digital Ministry HQ (Admin Dashboard)**: Manage weekly attendance reports, school assignments, facilitators roster, news CMS, volunteer inbox, donations ledger, and partnership inquiries via `localStorage`.

## Before Going Live
- Replace placeholder payment account numbers in `donate.html` and phone/email placeholders in `js/data.js`.
- Replace illustrative sample rows in `js/data.js` (`schoolAssignments`, `weeklyReports`, `facilitators`, `donations`, `partners`) with AGKMI's official records and photos.
- Connect `js/store.js` to a cloud backend (e.g., Cloudflare Workers + D1 or Supabase) with authenticated login for multi-device staff access.
