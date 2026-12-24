# EPI 553 notes: moving off RPubs

How the EPI 553 lecture notes moved from RPubs to <https://epi553.muntasirmasum.com>, how to keep working on the site, and what is left to do.

## Status (November 19, 2026)

- **Live:** <https://epi553.muntasirmasum.com>, served by GitHub Pages from the `gh-pages` branch of [muntasirmasum/epi553](https://github.com/muntasirmasum/epi553). HTTPS is enforced.
- **DNS:** CNAME record `epi553 → muntasirmasum.github.io` in Vercel DNS for muntasirmasum.com. The main site and its other records are unchanged.
- **Converted:** Lectures 01 to 05, Labs 1 to 3, and the four resource pages (Batch 1, published November 12, 2026); Lectures 06 to 11 with lab templates for every lecture lab (Batch 2, published November 16, 2026); Lectures 12 to 15, the logistic models, with three lab templates (Batch 3, published November 19, 2026).
- **Remaining:** Lectures 16 to 18 (counts, survival, and visualization) in one last batch, converted, checked, reviewed by Muntasir, then published.
- **Local copy:** `~/epi553`, also reachable as `epi553-site` inside the Spring 2027 `epi553` folder. The Spring 2026 sources are reachable as `Epi 553` in the same folder.

## Why this setup

RPubs stops accepting new documents and edits on June 30, 2027. Existing pages stay readable until December 31, 2031, but cannot be corrected after June 2027.

Posit Connect Cloud was the suggested replacement. Its free plan cannot use your own domain (that needs the $59/month plan), and Posit has retired RPubs, Quarto Pub, and bookdown.org hosting within about two years. Owning the address solves the underlying problem: the notes live at `epi553.muntasirmasum.com`, and the host behind it can change by editing one DNS record.

The site is one evolving Quarto website, not a new site each semester. Each lecture keeps one address across years; semester logistics stay in Brightspace. At the end of each semester, a git tag and a GitHub release preserve exactly what students saw.

## Day-to-day workflow

1. Open `~/epi553` in Positron.
2. Edit a `.qmd` file and preview with `quarto preview` in the terminal (it reloads as you save).
3. When it looks right, commit and push `main`, then publish:

   ```bash
   git add -A && git commit -m "Describe the change" && git push
   quarto publish gh-pages --no-prompt
   ```

Things to know:

- **Use uvr's R.** This project runs on `~/.uvr/r-versions/4.6.1`, not `/usr/local/bin/R`. uvr relinks some compiled packages to its own R, and `openssl` crashes under the system R. uvr already set Positron to use its R in this folder, and Quarto reads `QUARTO_R` from `_environment.local` (gitignored). On a new machine, see `README.md`.
- **Add packages with uvr**, never `install.packages()`: `uvr add <package>`. Restore everything with `uvr sync`.
- **Frozen results.** `execute: freeze: auto` stores computed output in `_freeze/`. A lecture reruns only when its `.qmd` changes. Commit `_freeze/` with the source.
- **First run needs internet.** BRFSS lectures load data with brfssdata, which downloads each survey year once and caches it.

## Converting a lecture

Repeat this for each remaining lecture. Simple Linear Regression (`lectures/simple-linear-regression.qmd`) is the worked example to copy from.

1. **Find the published source.** Each lecture folder in `Epi 553/Lectures Notes/` has an `rsconnect/documents/<file>/rpubs.com/rpubs/Publish Document.dcf`. The `.Rmd` named there is the version that went to RPubs. Keep its rendered HTML open for comparison.
2. **Copy it** to `lectures/<slug>.qmd`, using a short lowercase slug (for example `multiple-linear-regression`).
3. **Run the mechanical conversion:** `python3 tools/convert/rmd_to_qmd.py <source.Rmd> lectures/<slug>.qmd` (front matter, headings down one level, rules removed, `%>%` to `|>`, labeled blockquotes to callouts). Then convert chunk options to `#|` lines: in R, run `knitr::convert_chunk_header("lectures/<slug>.qmd", type = "yaml")`.
4. **Set the front matter:** `title`, a one-sentence `subtitle`, a `description` for the lecture card, `order` (course order number; it sorts the sidebar, the listing, and previous/next), `unit`, and `categories`. Author, dates, execute options, and figure size come from `lectures/_metadata.yml` (and the same file in `labs/` and `resources/`).
5. **Restructure for the site:**
   - Shift headings down one level (`#` becomes `##`); the title is the only top-level heading.
   - Remove `---` horizontal rules.
   - Add a "Learning objectives" note callout at the top, written from the lecture's own sections.
   - Turn quoted tips into callouts: interpretation tips become `callout-tip`, key distinctions `callout-important`, caveats and cautions `callout-warning`, side notes `callout-note`.
   - Replace em dashes in headings, captions, and plot titles with colons or commas.
6. **Load the data the new way.**
   - BRFSS: read only the needed variables with `read_brfss(year, vars = c(...))` followed by `janitor::clean_names()`, then the lecture's original recoding and `set.seed()` sample. Add the same code as a builder in `data-raw/check_reference_samples.R` and run `uvr run data-raw/check_reference_samples.R`. Every line must print `MATCH` against the Spring 2026 sample in `data-raw/reference-2026/` before you go on.
   - Lectures that read another lecture's `.rds` (Tests of Hypotheses, Logistic Part 2, Logistic Applications, Poisson) rebuild that sample with the same brfssdata code instead.
   - Delete `saveRDS()` side effects, absolute paths, and `cache=TRUE`.
7. **Modernize the code:** change `%>%` to `|>`. Check for `.` used as a pipe placeholder (for example `data = .`); `.` inside `~ round(., 2)` is fine.
8. **Lab and submission text:**
   - Lab setup chunks repeat the full data code so a student's lab file runs on its own.
   - Submission goes to Brightspace: the `.qmd` plus the rendered HTML, with the `embed-resources: true` YAML block shown in the pilot.
   - Print session info with the home folder shortened to `~` (copy the pilot's last chunk).
9. **Accessibility:**
   - Render once, open each PNG in `_site/lectures/<slug>_files/figure-html/`, and write a `fig-alt` for every figure that states the chart type, axes, and the pattern a student should see.
   - Interactive plotly figures cannot take `fig-alt`. Add a `[Figure description: ...]{.visually-hidden}` line after the chunk.
   - When a figure's numbers can change with the data, compute the alt text: `#| fig-alt: !expr sprintf("... %.1f ...", value)`. The objects must exist before the chunk runs, and the expression must not contain a colon followed by a space (YAML reads it as a key).
   - Run the checker (below) and fix every violation, in light and dark mode at 1280 and 320 pixels wide.
10. **Nothing to add to the sidebar:** it lists every `lectures/*.qmd` (and `labs/lab-*.qmd`, `resources/*.qmd`) and sorts by `order`. Lectures are numbered automatically in that order, so give the next lecture the next `order` number without gaps. Student templates go in `labs/templates/template-*.qmd` or `resources/templates/`, which are copied to the site but not rendered. For a lecture lab, build the template with `python3 tools/convert/lab_template.py lectures/<slug>.qmd labs/templates/template-<slug>-lab.qmd "<Title> Lab"` (it needs a `lab-setup` chunk and `### Task N` headings), add a download button to the lab intro, and render the template on its own to check it.
11. **Check against the published version.** Compare key numbers (coefficients, odds ratios, p-values, test statistics) with the RPubs HTML. Read every sentence that states a conclusion: hard-coded words like "reject" or "significant" must agree with the numbers. Make them follow the result with inline R, as in the pilot's hypothesis test.
12. **Publish** (workflow above).

### Accessibility checker

`tools/a11y/check.js` runs axe-core (WCAG 2.0 and 2.1, levels A and AA) on rendered pages in light and dark mode, at desktop width and at 320 px, and reports horizontal overflow.

```bash
cd tools/a11y && npm install && cd ../..        # once
quarto render
(cd _site && python3 -m http.server 4321 &)     # serve the site locally
NODE_PATH=$(npm root -g) node tools/a11y/check.js http://localhost:4321/ \
  index.html lectures/index.html lectures/<slug>.html
```

It needs Node, Google Chrome, and Playwright installed globally (`npm install -g playwright`). Aim for `TOTAL violation groups: 0`. Automated checks catch only part of WCAG, so also read the alt text against the figures and tab through the page with the keyboard.

## Remaining lectures

Paths are relative to `Spring 2026/Epi 553/Lectures Notes/`. Lecture numbers follow the Spring 2026 order.

| # | Lecture | Published source | Data | Notes |
|---|---------|------------------|------|-------|
| 16 | Poisson Regression | `Poisson and Survival/Poisson_Regression_Lecture.Rmd` | BRFSS 2020 | Rebuild the sample from `lectures/logistic-part-1.qmd` (never-smokers restored with `SMOKE100`, so numbers will differ from Spring 2026); no local HTML, compare with RPubs |
| 17 | Survival Analysis | `Poisson and Survival/Survival_Analysis_Lecture.Rmd` | `survival::lung` | No local HTML, compare with RPubs |
| 18 | Data Visualization in R | `Data Visualization/Data_Visualization_Lecture.Rmd` | Several packages | `tigris` needs internet; `waffle` is already in `uvr.toml` (from `cran/waffle@master`); link the existing slide deck at muntasirmasum.github.io/epi553-data-viz |

Labs and resources are all converted (Batch 1). Each lab page offers its student template (`labs/templates/template-*.qmd`) as a download; brfssdata replaced the data zips.

## Never publish

TA lab solutions (`*_Lab_Solution_TA.*`), anything in `Final Paper/` (student work), quizzes, exams, grading rubrics (Lab 2's TA rubric was removed from the student page), raw XPT files, `rsconnect/` folders, `*_cache/` folders, and the personal PDF in `Lectures Notes/` (`Confirmation - Wells Fargo.pdf`).

## Other to-dos

- **Batch 4 (Lectures 16 to 18).** Convert with the steps above, and follow the December 2026 display fixes: put interactive plot titles in `fig-cap` (phones cut off titles inside the plot), add `#| fig-show: hold` to chunks that end with `par(mfrow = c(1, 1))`, caption every figure, and give each callout its own title.
- **Your website (after Batch 4).** The EPI 553 card on muntasirmasum.com's teaching page now leads with the course site (November 12, 2026) and keeps a secondary "Remaining lectures on RPubs" button. Once lectures 06 to 18 are published, remove that button and the paragraph's last sentence ("The course site holds the lectures moved so far; the rest are still on RPubs."). Work in `Summer 2026/academic-website/design-port`, `teaching.html` lines 79 to 84; pushing to `main` redeploys on Vercel.
- **Brightspace.** Point the Spring 2027 course shell to the new lecture addresses.
- **Lab pages (checked December 23, 2026).** All 14 student templates render, and the lecture-lab templates match their lectures. Still to do:
  - Add the "Sunday at 11:59 PM" submission line (wording in `lectures/dummy-variables.qmd`) to Lab 1, Statistical Modeling, and Simple Linear Regression.
  - Diagnostics, Part 3 (take-home lab): decide whether students submit it, then add submission instructions.
- **TA lab solutions (not started as of December 23, 2026).** Seven need a new solution: Lab 1, Lab 2, Statistical Modeling, Simple Linear Regression, Logistic Regression Parts 1 and 2, and Polytomous. Three need a small update: Multiple Linear Regression, Dummy Variables, and Tests of Hypotheses. No change is noted for Lab 3, Confounding, Model Selection, or Diagnostics. Regenerate these from the new pages before the labs are used:
  - Simple Linear Regression: the lab now uses the lecture's 3,000 adults, and the published version's conclusion was wrong (see below).
  - Lab 1 (adults only now) and Lab 2 (Part A drops underweight adults; Part B uses the 2009-2010 cycle only).
  - The Statistical Modeling lab (the BRFSS 2023 sample was redefined).
  - Batch 2 labs keep their samples, so their solutions stay valid except: Multiple Linear Regression Task 5a (Residuals vs. Leverage instead of Cook's distance), Dummy Variables Task 4b (coefficients for age, sex, physical health days, and sleep), and the Tests of Hypotheses pair lab (one shared file per pair).
  - Batch 3: Logistic Regression Part 1, Part 2, and Polytomous labs. Their samples now include never-smokers (the 2026 samples held only people who had ever smoked), so every number changed. Part 2 also gained the 25-point completion credit (total 100), and Polytomous Task 3d now asks for `plot(show_ci = FALSE)`.
  The Batch 1 change log lists every content change.
- **Content to review in the pilot.**
  - The learning objectives are new text.
  - Section 8.2 calls the residual curve "very slight", but it bends from about -5 to +1.5.
- **Corrections carried over from Spring 2026.**
  - The published page said "we reject H0" at p = 0.396; the new page states the conclusion from the p-value.
  - The diagnostic plot drew Cook's distance where the text described Residuals vs. Leverage; the new page uses R's default panels.
  - Check the other lectures for the same two kinds of mismatch.
- **RPubs, before June 30, 2027.** Update each of the 25 EPI 553 documents on RPubs with a short "This lecture has moved to <new address>" note at the top. From Positron's R console, use `rsconnect::rpubsUpload(title, contentFile, originalDoc, id = <id from the lecture's .dcf>)`; test on one document first. Leave the 25 older UTSA documents alone.

## Each semester

- **At the end:** `git tag spring-2027 && git push --tags`, then create a GitHub release with the rendered `_site` folder zipped.
- **At the start:** update `_variables.yml` (semester, instructor details) and the schedule page, then publish.

## Adding another course

Copy `_extensions/muntasirmasum/course/` (theme, brand, accessibility fixes) into a new repository, add the same `include-after-body` and `theme` lines to its `_quarto.yml`, and give it its own subdomain (for example `epi501.muntasirmasum.com`) with one more CNAME record. Later, the extension can move to its own repository so one fix updates every course.

## Known small issues

- The footer year (© 2026) is hard-coded in `_quarto.yml`.
