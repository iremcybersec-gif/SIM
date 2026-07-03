# SIM — Security Incident Mapping

A lightweight web platform for rapidly and (optionally) anonymously reporting
security incidents across the **AAUA campus and villa community** — theft,
assault, stabbing, rape, robbery, harassment.

**Course:** SEN 202 — Weekend Dev 1 · **Lecturer:** Dr. O. O. Ajayi

## What's here

| Path | Deliverable |
|------|-------------|
| `index.html` | The mini web interface (report form + live feed + threat heatmap). Open it in any browser. |
| `docs/questionnaire_design.md` | Google Form elicitation design (3 stakeholder groups, close-ended only). |
| `scripts/populate_form.py` | Automated verification layer — seeds 100 mock responses into your own Google Form. |
| `docs/ishikawa.drawio` | Ishikawa (fishbone) problem analysis — import into diagrams.net. |
| `docs/use_case.drawio` | UML use-case diagram with `<<include>>` / `<<extend>>` — import into diagrams.net. |
| `docs/SRS_SIM.docx` | Software Requirements Specification (functional + non-functional + DIP-M), formatted at font size 10. |

## Run the interface
Just open `index.html` in a browser. Submit a report and watch the feed and
heatmap update. All state is in memory (demo only).

## Seed the Google Form (optional)
1. Build the form from `docs/questionnaire_design.md`.
2. In `scripts/populate_form.py`, replace `FORM_ID` and the `entry.*` tokens
   with your form's real values (read them from a *pre-filled link*).
3. `pip install requests` then `python scripts/populate_form.py`.
4. Delete the mock responses before collecting real data.

## Diagrams
Open [diagrams.net](https://app.diagrams.net) → **File → Open** →
select the `.drawio` file. Export to PNG/PDF for printing.

## Tech
Vanilla HTML5 / CSS / JavaScript. No build step, no frameworks — KISS by design.
