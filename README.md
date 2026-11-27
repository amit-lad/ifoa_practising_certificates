# ifoa_practising_certificates

A dashboard of IFoA practising certificate holders over time. Each week the [IFoA public directory](https://my.actuaries.org.uk) is searched for Fellows holding each type of practising certificate, and the snapshots are combined into one record per spell of holding a certificate. The [Quarto dashboard](https://quarto.org/docs/dashboards/) filters the data in the browser (Observable JS), so the site is fully static.

## How it runs

- **GitHub Actions updates the data.** The `update_data` workflow runs `update_data.R` early every Sunday morning, at 03:00 UTC (and on demand from the Actions tab). It scrapes the directory, rebuilds the database and commits any changes to `main`. If the database changed since the last run, it emails a summary (see [Change emails](#change-emails)). If any search fails, or the scrape finds no one, the workflow fails without committing anything.
- **GitHub Actions also runs the tests.** The `tests` workflow runs them on every pull request, and on pushes that change the R code, tests or packages.
- **Netlify renders the site.** Each push to `main` triggers a Netlify build (`netlify.toml`), which installs Quarto, renders `dashboard/` and publishes `dashboard/_site/`. The dashboard has no R code, so the build needs only Quarto. The rendered site is not committed.

## Repository layout

```
update_data.R        Scrape the directory, then rebuild the database
R/                   Functions used by update_data.R
  certificates.R     The certificate types: names, labels and search values
  scrape.R           Search the directory and save a snapshot
  database.R         Combine snapshots into spells; write the outputs
  changes.R          Compare the database before and after; write the email
data/
  raw/               One snapshot per run (daily until Nov 2026): raw_results_<date>.rds
  database/          certificate_database.rds (spells) and snapshot_dates.rds
dashboard/
  index.qmd          The dashboard
  dashboard_data.json  The data the dashboard loads, written by update_data.R
  netlify_build.sh   Netlify's build: install Quarto and render
tests/
  testthat.R         Run the tests
  testthat/          Tests for the spell logic and the scraper
netlify.toml         Netlify settings
.github/workflows/   update_data (weekly) and tests
```

## Requirements

- **R 4.6.2** (see `renv.lock`), for updating the data and running the tests
- **Quarto 1.11.9** (the version Netlify uses; it bundles Pandoc), for rendering

R packages are managed with `renv`. The `.Rprofile` activates `renv` automatically; install the locked packages with:

```bash
Rscript -e 'renv::restore(prompt = FALSE)'
```

## Update the data

From the repository root:

```bash
Rscript update_data.R
```

This needs **network access** to `my.actuaries.org.uk`. Each search is retried up to 3 times. If one still fails, the script stops with an error and saves nothing, since a partial snapshot would count everyone it missed as relinquishing their certificate. It also stops if every search finds no one, since that means the directory is down or has changed.

To rebuild the database from the existing snapshots without scraping:

```bash
Rscript update_data.R --no-scrape
```

If the database changed, either command also writes an email listing the changes to `email/subject.txt` and `email/email.html`, for the workflow to send. It's not committed.

### How the database is built

`data/database/certificate_database.rds` has one row per spell of holding a certificate, and `data/database/snapshot_dates.rds` lists the dates with a successful scrape. From the first weekly snapshot (29 November 2026), a certificate counts as relinquished on the first successful snapshot its holder is missing from, and a new spell starts if they reappear. The daily snapshots before then often missed people for a day or two, so for those a certificate only counts as relinquished once it has been missing from at least 3 successful snapshots spanning more than 30 days. Days with no snapshot, including empty snapshots saved before the scrape started failing on them, are treated as missing data, not as everyone leaving.

## Render and view the site locally

```bash
quarto render dashboard
```

The page loads its data, stylesheets and scripts from files next to `index.html`, so serve the folder over HTTP rather than opening the file directly:

```bash
python3 -m http.server 8080 --directory dashboard/_site
```

Then visit `http://localhost:8080/`.

## Tests

The tests check the spell logic (when a certificate counts as held, relinquished or held again), how each certificate is recognised, and how the scraper turns API results into rows. They use made-up snapshots and don't need network access:

```bash
Rscript tests/testthat.R
```

## Change emails

When the database changes, the `update_data` workflow emails every change since the last run, with a link to the [dashboard](https://practising-certificates.dashboards.amitlad.com/):
- **Gained:** certificates that are new in the database.
- **Relinquished:** certificates whose holders are missing from this run's snapshot.
- **Other changes:** a holder's fellowship, qualification year, CERA status or regulatory record changed.

Runs with no changes send nothing. A run started by hand between the weekly runs takes its own email, so the next weekly email covers only the changes after it.

The email is sent through Gmail. To set it up:

1. Turn on 2-Step Verification for the Google account, then create an [app password](https://myaccount.google.com/apppasswords) for it.
2. In the repository's **Settings > Secrets and variables > Actions**, add these repository secrets:

   | Secret | |
   | --- | --- |
   | `MAIL_USERNAME` | The Gmail address that sends the email |
   | `MAIL_PASSWORD` | The app password (not the account's own password) |
   | `MAIL_TO` | Optional: who receives it, comma separated. Defaults to `MAIL_USERNAME` |

Without `MAIL_USERNAME` the email step is skipped, and the rest of the run is unaffected.

## Failure notifications

GitHub emails you when a scheduled workflow run fails, if your notification settings allow it: in GitHub, go to **Settings → Notifications → System → Actions** and choose email notifications (optionally for failed workflows only). The emails go to whoever last changed the workflow's schedule.

## Code style

The R code follows the [tidyverse style guide](https://style.tidyverse.org/). [styler](https://styler.r-lib.org/) and [lintr](https://lintr.r-lib.org/) are development tools only, so they aren't in `renv.lock`; install them with `renv::install(c("styler", "lintr"))`. Then format and check the code with:

```bash
Rscript -e 'styler::style_dir(exclude_dirs = "renv")'
```

```bash
Rscript -e 'lintr::lint_dir()'
```

## Licence

GPL-3.0; see [LICENSE](LICENSE).
