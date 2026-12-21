# Contributing to ARA 2919 — Home Guardian

Thank you for helping the Home Guardian keep homes safe and sound. Local-first, trilingual (EN/PT/ES) Organization agent: one `index.html`, no build, account or network.

## Ground rules
- **Local-first:** safety notes, codes, layouts and routines stay on the device. No trackers, analytics, remote fonts, CDNs or uploads — safety information is private by design.
- **i18n parity:** every string in English, Português (PT-BR) and Español with the same meaning; keep the three READMEs in step.
- **Guardian focus:** locks, alarms, hazards, water/power shut-offs, away mode and emergency readiness. Advice must be testable in a real home and never encourage risky DIY beyond a layperson's competence.
- **Accessibility:** labels, focus, contrast and touch targets for children, elders and everyone between.

## Making a change
1. Edit `index.html` or docs directly; nothing to install.
2. Walk the flow in EN, PT and ES.
3. Run:

   ```sh
   node tests/run.mjs
   ```

4. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
5. Add a `CHANGELOG.md` line under Unreleased.

## Pull requests
- One topic per PR, clear title (for example `Add alarm-test reminder in PT/ES`).
- Say what a household can now check or prevent that it could not before; note the `node tests/run.mjs` result.
- CI (`.github/workflows/ci.yml`) runs the same command; Pages deploys `main` via `.github/workflows/pages.yml`.

## Português
Mantenha local-first (notas de segurança no aparelho, sem rastreadores nem rede), paridade i18n EN/PT/ES e o foco do Guardião da Casa: fechaduras, alarmes, riscos, registros de água/energia, modo viagem e emergências. Abra nos três idiomas e rode `node tests/run.mjs` antes de enviar.

## Español
Mantén local-first (notas de seguridad en el dispositivo, sin rastreadores ni red), paridad i18n EN/PT/ES y el foco del Guardián del Hogar: cerraduras, alarmas, riesgos, llaves de agua/energía, modo viaje y emergencias. Abre en los tres idiomas y ejecuta `node tests/run.mjs` antes de enviar.
