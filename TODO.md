# TODO — TechPath Connect App

- [x] App workspace — Replace the assignment/marketing landing page with a responsive learner workspace using persistent app navigation for Overview, Learn, Portfolio, Find opportunities, Applications, and Profile; clearly identify the current account as a local preview.
- [x] Learning library — Display pathways across technology, design, business, communication, and career skills; support search and category filtering; allow a learner to add a pathway, continue it, and save progress.
- [x] Portfolio management — Show a learner profile and projects; allow adding, editing, and removing projects; let the learner toggle portfolio-preview visibility and edit profile details.
- [x] Opportunity board — Display searchable, filterable early-career sample roles; allow saving and unsaving opportunities; clearly mark examples as non-live and explain the planned verification process.
- [x] Application tracker — Allow a learner to record a demo application from an example role and show its status in Applications; clearly state that nothing is sent to employers.
- [x] Local data persistence — Save course progress, portfolio changes, saved opportunities, applications, and profile preferences in browser local storage; do not imply cloud sync, live authentication, or backend services.
- [x] Accessible mobile-first behavior — Support responsive navigation and usable forms/buttons on small screens, labeled controls, semantic landmarks, keyboard focus, and clear local-preview disclosures.
- [x] Preserve TechPath identity — Use the TechPath Connect brand and clean learning-to-employment vocabulary throughout the app.


## Verification evidence

- `pnpm check`, `pnpm build:static`, and `git diff --check` completed successfully.
- The homepage and `/manus-routes.json` returned HTTP 200; the manifest is valid JSON and names the learner workspace.
- Desktop (1440×1000) and mobile (390×844) layouts were visually inspected; mobile content reflows and the nonfunctional header-search icon is hidden at phone widths.
- Browser flows verified course category/search filtering, pathway enrollment and progress; portfolio add/edit/remove, profile editing and visibility; opportunity filters/search/save/unsave/demo application; the Applications tracker; and local-storage persistence across reload.
- Sandbox test data was reset to the original sample defaults. The preview remains front-end/local only: no sign-in, backend, live vacancies, or employer application submissions.
