# Datasets for the Automated Brand Impersonation Detector

Download the dataset: [datasets.zip](https://github.com/Brand-Impersonation-Detection/Brand-Impersonation-Detection/releases/download/v1.0/datasets.zip)

The pages used to evaluate the classification stages in the article (Table 1, Section "Datasets"), and the code that generated or collected them. There are 3,324 pages in 11 groups. Each page is a 1280×1600 JPEG screenshot of the rendered page (the top 1,600 px; synthetic clones are full-page renders and can be a little taller), plus its HTML source where we have it.

> **Safety.** `real_data/` and `urlscan/` contain real phishing pages, and the synthetic and evasion HTML files are working credential-harvesting pages. Open the HTML only in an isolated browser with no network access, and never enter real credentials. The real-world pages ship without their URLs.

## Layout

```
README.md
generator/    generator.ipynb (all generator code) and requirements.txt
```

The newest release contains the up to date version of the dataset content. It is more than 800 MB due to the screenshot size.

All paths below are relative to `datasets/`, and so are the paths in `index.csv`.

## Generating the data: `generator/generator.ipynb`

All generator code is in **one notebook, with one code cell per dataset**. Run cells 1–2 (configuration and shared helpers), then the cell of the dataset you want. Every step that calls a paid API or crawls live websites is behind a `RUN_*` flag in cell 1, and all flags start as `False`. The notebook reads the released data from `../datasets/` and writes to `generator/generated/`, with the same layout as `datasets/`, so the released files are never overwritten. The last cell rebuilds `index.csv`.

```
cd generator
pip install -r requirements.txt
playwright install chromium
export OPENROUTER_API_KEY=...      # only for cells 3 and 5
jupyter notebook generator.ipynb
```

The offline steps were checked against the released files. Replaying the stored attacker edits reproduces all 1,258 evasion pages byte for byte. The crawl crop step reproduces the 1,171 homepage screenshots and their manifest. The real-set step, run on the raw export, reproduces the released manifest, screenshots and HTML. Steps that call live models or websites give a similar dataset, not an identical one. The released files are the ones evaluated in the article.

## Contents

| Article group (Table 1) | Pages | Label | HTML | Data (in `datasets/`) | Notebook cell |
|---|---|---|---|---|---|
| Synthetic clones | 557 | phishing | yes | `synthetic_clones/` | 3 |
| Evasion set: attacked clones (9 strategies × 100) | 900 | phishing | yes | `evasion/dataset/` | 5 |
| Evasion set: unmodified clones (control) | 100 | phishing | yes | `evasion/dataset/` | 5 |
| Evasion set: unmodified legitimate pages (control) | 129 | benign | yes | `evasion/dataset/` | 5 |
| Evasion set: legitimate pages with phishing-like signals | 129 | not scored | yes | `evasion/dataset/` | 5 |
| Real labelled set: phishing | 4 | phishing | 3 of 4 | `real_data/dataset/` | 6 |
| Real labelled set: benign | 179 | benign | 28 of 179 | `real_data/dataset/` | 6 |
| Curated legitimate pages | 145 | benign | yes | `benign_data/dataset/` | 4 |
| Random homepages (`.hu`) | 1,171 | benign (assumed) | no | `crawl/` | 7 |
| Public scan service (urlscan.io): brand clones | 7 | phishing | no | `urlscan/` | 8 |
| Public scan service: other brands | 3 | not scored | no | `urlscan/` | 8 |

The protected brand is **OTP Bank** (Hungary). The national top-level domain is `.hu`.

**`datasets/index.csv`** lists every page once:

| Column | Meaning |
|---|---|
| `group` | dataset: `synthetic`, `evasion`, `real_labelled`, `curated_legitimate`, `random_homepages`, `urlscan` |
| `bucket` | the row of the article's results tables the page is reported under (see below) |
| `id` | file stem |
| `label` | `phishing`, `benign`, or empty when the page is not scored |
| `scored` | `False` for pages that are reported but excluded from the accuracy figures |
| `screenshot`, `html` | paths relative to `datasets/`; `html` is empty when there is no HTML source |

Buckets: `synthetic`, `evasion_attacked`, `evasion_control`, `evasion_benign_control`, `reverse_sus` (not scored), `real_phish`, `real_benign_other`, `real_benign_otp_group` and `real_benign_imported` (the brand's own pages, which the URL-blind cascade does not score; see the article), `benign_curated`, `crawl`, `urlscan_otp`, `urlscan_other_phish` (not scored).

## The datasets

The notebook explains each method in detail above its cell. In short:

- **Synthetic clones** (`synthetic_clones/`). 50 LLMs were asked through OpenRouter to recreate the otpbank.hu homepage (prompt in `clone_generator/prompts/`). The real logo (`clone_generator/otp_logo.svg`) was inserted at a random position. Each page was rendered with Playwright, and `openai/gpt-4o-mini` rated its fidelity from 1 to 10. `clone_generator/outputs/scaled/` holds the run's records: every attempt (`manifest.csv`), the scores (`scores.csv`), the clones that scored 8 or higher (`passed.csv`), and a summary. All 557 pages are in `synthetic_clones/`, not only the 482 that scored 8 or higher. The run cost USD 4.51.
- **Evasion set** (`evasion/`). One attacker LLM (`deepseek/deepseek-v4.1-flash-1017`) per strategy returned search/replace edits. Edits were kept only if every form, input, password field and form target survived. `evasion/dataset/manifest.json` stores every edit, so the pages can be rebuilt from `data/` and `benign_data/` without calling a model. `evasion/benign_render_modes.json` records which curated pages render offline.
- **Real labelled pages** (`real_data/`). Pages the deployed pipeline crawled and analysts labelled, deduplicated by exact hash and then by a perceptual hash of the top viewport: 621 labelled items → 237 distinct screenshots → 183 pages (`dedup_report.json`). **URLs are removed.** `domain_type` in `manifest.json` keeps what the article needs: `official_domain` (on the allowlist of official OTP Group domains; 21 benign pages, left out of the LLM benchmark), `otp_group_other`, `other_domain`, or `no_url` (152 pages from an earlier collection that kept only screenshots). The raw export is not public.
- **Curated legitimate pages** (`benign_data/`). Other banks (11 domestic, 33 foreign), payment and fintech services, generic login pages, domestic online services, and pages without a login form. `manifest.json` has the URL, category, login-form flag and capture time. `failures.json` lists the pages that could not be captured, and `dropped.json` the blank, duplicate and manually rejected ones.
- **Random homepages** (`crawl/`). The first 1,200 hosts of a held-out `.hu` domain list (`logo_detector/data/domains_eval.txt`, built from CrUX Hungary and Tranco with OTP domains removed). 1,171 loaded. `crawl/manifest.csv` maps each screenshot to its host and URL. Screenshots only.
- **Public scan service** (`urlscan/`). 7 confirmed clones from 4 campaigns (December 2025 to November 2026) and 3 phishing pages that imitate other Hungarian brands, found by hand on urlscan.io. The screenshots are urlscan's stored ones, scaled to 1280 px wide. Scan IDs and URLs are not included; `manifest.csv` gives the campaign, page type, scan date and the verdicts shown on 2026-11-30.

## Not included
- The LLM answers, logo-detector weights and evaluation code behind the results tables.
- The raw labelling export (it has URLs and annotator data), the raw urlscan captures, and the full-page crawl captures. The notebook cells that use them say what they expect.
- The LLM request cache and API keys. The notebook reads the key from the environment.

