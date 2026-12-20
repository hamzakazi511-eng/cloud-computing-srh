# Key prompts (Hamza Kazi, SHP06 Coastline Fashion)

I used Claude as an assistant through the workshops and the redesign. I usually pasted the workshop text and screenshots from Cloud Shell or the console, and asked for the next step. Below are the prompts that mattered most, and what I checked or changed in the output.

## 1. Workshops 5-11: step by step help
**Prompt:** "Step for completing the workshop no 5" (and the same for each workshop), with the workshop text and screenshots of my terminal.
**What I changed or checked:** I ran every command myself in my own project `cc-hamza` and checked the results on screen before moving on. When something failed I sent the error back instead of skipping it: a slow Docker Hub pull (fixed by pulling through `mirror.gcr.io`), a `git push` rejected because my token had no workflow scope (I added that permission to the token), and a pull request that targeted the upstream repo (I changed the base to my fork).

## 2. Dataflow transforms (session 7)
**Prompt:** asked for help completing the TODOs in `transforms.py` (`parse_event`, `event_timestamp`, `dedupe_key`).
**What I changed or checked:** I did not accept the code on sight. I ran the tests and only kept it once all 13 passed, then checked in the live table that duplicates were gone (deduplication on `event_id`).

## 3. CI with GitHub Actions (session 10)
**Prompt:** asked how to add CI that checks Terraform formatting and runs the Python tests.
**What I changed or checked:** the first run went red. The output only covered the new workflow, but the failing file was the session 1 `main.tf`, so I ran `terraform fmt` on it and pushed again until the run was green. Pull request #1 shows the red and then green run.

## 4. README and deploy order
**Prompt:** asked for a README that explains my platform, how to deploy it from scratch and how to switch it off.
**What I changed or checked:** the first version started the deploy order at the wrong session. The raw bucket is created in session 01, so I corrected the order (commit `e078edc`).

## 5. Cost estimate against the new budgets
**Prompt:** after Shyam's "Update to the Budgets" email, asked what to change in my cost calculation and where each number came from.
**What I changed or checked:** I opened my own `docs/cost-estimate.md` and compared it with the slides. That showed an error in the output: the $12.50 for dashboards is for all 25 shippers, not Coastline alone, so Coastline's share is at most about $6 a month, not about $14. I corrected the slides and the file, and only committed once every number matched my own table.

## 6. Board presentation and script
**Prompt:** "create the presentation please by following the point. we are shp06", with the session 11 and 12 recordings and the board format. Later: "can you make script more simple for the presentation".
**What I changed or checked:** I asked for a simpler script with short sentences, wrote the risks part (slide 10) in my own words, and asked for the other slides in the same style. I also asked for each slide to be explained (webhook, dataset per shipper, dual-region, renamed fields) until I could explain it without notes.

## 7. Report section 5 and ADRs after the board
**Prompt:** asked what was still missing for the hand-in.
**What I changed or checked:** the command to update ADR 002 changed nothing, because the real line in my file was worded differently. I checked the file with `grep`, saw it still said "Proposed for ocean", and fixed it with the exact wording. I also searched the report for the old $25 budget and updated every place that still used it.
