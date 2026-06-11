# Course Brochure Download (Mautic Campaign Library template)

Form-driven lead capture: prospects submit the **Brochure Request** form, the PDF brochure download starts via a form action, and contacts who download it get a thank-you email.

**Industry:** Education, Non-profit · **Keywords:** form, asset, pdf, lead-generation, download

## Contents
- 1 campaign (2 events: `asset.download` decision + `email.send` on the "yes" path)
- 1 form (email + custom "Organization type" field + submit), 1 form action (`asset.download`)
- 1 custom lead field, 1 PDF asset, 1 email

## Structure
- `entity_data.json` — campaign export (Campaign Library Phase 1 format)
- `composer.json` — Packagist / Marketplace metadata (`type: mautic-resource`)
- `assets/course-brochure.pdf` — the downloadable asset referenced by the campaign
