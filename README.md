# Hi, I'm Isabelle Alecrim Fonseca 👋

**QA Automation Engineer — Python · pytest · Playwright · REST API testing**

I found the product I now test. **[MALYZ](https://github.com/isabelle-automation)** is the SaaS platform I created for cleaning-service companies — scheduling, a client portal, weekly closings, and payments between owners and their teams. Because real people's income runs through it, I built its QA automation myself, journey by journey, and I hold my own product to the standard I'd bring to any team: *an item only counts as done when an automated test proves it working.*

## 🔬 Featured project: [malyz-qa-automation](https://github.com/isabelle-automation/malyz-qa-automation)

The regression suite that guards MALYZ on every build:

- **20 API journey tests across 14 product requirements** — published-week scheduling, repasse settlements, phased invoicing, revenue goals, margin & retention alerts, the accountant package, the embedded booking form — each one named after the requirement it proves.
- **A canary test with a real defect story:** the suite rebuilds the database migration chain in a disposable Postgres and proves it goes *red* on the chain where rescheduling was broken (a `TIME` × `TEXT` comparison in a trigger) and *green* on the fixed chain. A suite that never failed on a known-broken build proves nothing.
- **3 Playwright end-to-end journeys** (schedule across three languages/roles, finance settlement, onboarding with e-mail confirmation and password recovery), with named steps and screenshot + trace evidence on failure.
- **Disposable everything:** every run creates fresh accounts and a fresh company, confirms them through the real e-mail link, and never touches production — enforced in code.

**Stack:** Python · pytest · Playwright · REST APIs · Supabase/PostgreSQL · SQL · Git/GitHub

## 🧹 MALYZ — the product

A trilingual (EN/ES/PT) management platform for cleaning companies, built for the Latina and Hispanic owners who run much of the US cleaning industry: agenda with a published client view, weekly closing with per-helper settlements, quotes and phased invoicing, and an assistant that helps owners run the week. I founded it, I specify it, and — through the suite above — I test it.

## 🛠️ Skills

- **Test automation:** Python, pytest (fixtures, markers, JUnit reporting), Playwright (page objects, traces)
- **API & data:** REST API testing, SQL, PostgreSQL, Supabase (Auth, PostgREST, RLS, migrations)
- **Test design:** end-to-end journey design, positive/negative controls, defect reproduction and isolation, regression strategy
- **Tools:** Git, GitHub, Linux, disposable-environment harnesses

## 📚 Currently studying

I'm deepening my Python and Playwright practice and studying test architecture — deliberately, in the open, on the suite above: every concept I learn gets applied to a real journey protecting a real product. My background before tech is 12 years in professional childcare, where meticulous records, reliability, and being trusted inside people's homes were the job — the same instincts, pointed at software.

---

*I don't just test MALYZ. I built the business, I know exactly how it can fail the people who depend on it — and I wrote the tests so it doesn't.*
