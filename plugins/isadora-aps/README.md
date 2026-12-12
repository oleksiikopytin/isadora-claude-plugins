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
| regulation-watch | Finds every place on the site that still shows an old payroll, tax or HR figure, checks it against official sources, and fixes it live or sends draft copies for compliance review (Pending, with a note and sources), including text inside page sections. Ends with a change log for sign-off. Optionally writes a news post for customers. |
| case-study-builder | Writes a Case Study in the site's own layout from notes, reusing real testimonials and logos, and saves it as a draft. |

## Before using

An administrator should, under **Settings → Website Assistant → Content freshness**:

- tick **Posts**, **Glossary**, **Case Studies**, **Testimonials** and **Partners**, and also **Products** and **Industries**: with the newer website plugin, their page sections can be checked and fixed too;
- add the official sources: `irs.gov`, `ssa.gov`, `dol.gov`, `healthcare.gov`, `cms.gov`.

These skills work best with the newer website plugin, which has text inside page sections, send-for-review, the change log and earlier versions. With an older plugin they still work, but text inside page sections has to be changed by hand in WordPress.
