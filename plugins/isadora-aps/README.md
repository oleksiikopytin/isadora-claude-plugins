# isadora-aps

Extra skills for the APS Payroll website (pilot). Install together with **isadora-website**: these skills use its website connector and its other skills (**write-post**, **social-post**, **edit-page-text**, **undo-change**).

## What you can ask

| Task | Try saying |
|---|---|
| Update figures after a rule change | "The 2027 Social Security wage base is out, update our site" |
| Year-end check of payroll and tax figures | "Is our year-end content ready for January?" |
| Turn a customer win into a Case Study | "Make a case study from these call notes" |

## Skills

| Skill | What it does |
|---|---|
| regulation-watch | Finds every place on the site that still shows an old payroll, tax or HR figure, checks it against official sources, and fixes it live or as draft copies for compliance review. Optionally writes a news post for customers. |
| case-study-builder | Writes a Case Study in the site's own layout from notes, reusing real testimonials and logos, and saves it as a draft. |

## Before using

An administrator should, under **Settings → Website Assistant → Content freshness**:

- tick **Posts**, **Glossary**, **Case Studies**, **Testimonials** and **Partners**;
- add the official sources: `irs.gov`, `ssa.gov`, `dol.gov`, `healthcare.gov`, `cms.gov`.
