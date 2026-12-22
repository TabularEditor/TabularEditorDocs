# TabularEditorDocsTest3

This is the GitHub repository for the Tabular Editor documentation site, https://docs.tabulareditor.com. The repository contains documentation articles for both the open-source Tabular Editor 2.x as well as the commercial Tabular Editor 3, including articles for common features and C# scripting documentation.

# Technical details

The site uses [DocFX](https://dotnet.github.io/docfx/) and GitHub flavoured markdown for all articles. Multi-language support is provided through the `localizedContent/` directory.

# How to contribute

All contributions are welcome. We will review all pull requests submitted.

For convenience for typical contributions, we have built a simple wrapper around the build process.
Unless you are working specifically on localization or the build process itself, you should be able to get by with the `run` script.

Getting started:
1. Make sure you have Bash installed (included in most Linux distros, macOS, and [Git for Windows](https://git-scm.com/install/windows))
2. From the repo root, run the setup check and install any tools it reports as missing
   - (Linux distros and macOS): `./run setup`
   - (Windows): `bash run setup` (after this run everything from Git Bash)
3. To iterate on docs and see a preview in your browser:
   - in one terminal: `./run serve`: launches a localhost server that renders the docs at http://localhost:8080 where you can see the docs as they will be rendered on the docs website
   - in another terminal: `./run watch`: regenerates the rendered site every time you save a change to a markdown document, so you can refresh your browser to see it

These commands all build and work only on the English language docs, as the English markdown is our canonical version of documentation and the language we expect contributions in.

For more info, try `./run help` and `./run <subcommand> help`.
If you'd like more detail, [check out the run script README](build_scripts/run_scripts/README.md).

If you want to have more control over the build process, continue reading below about the `build-docs.py` script.

# Advanced build Script Usage

The `build-docs.py` script handles all documentation building tasks including multi-language support.
Make sure you have Python >=3.11 and docfx installed, the latter either globally or locally.

## Using build-docs.py directly

```bash
# Build and serve locally (English only, for development)
python build-docs.py --serve

# Or build all languages and serve with Azure Static Web Apps CLI
python build-docs.py --all
swa start _site
```

## Commands

| Command | Description |
|---------|-------------|
| `python build-docs.py` | Build all languages (default) |
| `python build-docs.py --all` | Build all languages |
| `python build-docs.py --lang en` | Build English only |
| `python build-docs.py --lang es zh` | Build specific languages |
| `python build-docs.py --list` | List available languages |
| `python build-docs.py --serve` | Build English and serve locally |

## Options

| Option | Description |
|--------|-------------|
| `--all` | Build all available languages |
| `--lang LANGS` | Build specific language(s), space-separated |
| `--list` | List available languages and exit |
| `--serve` | Build and serve locally (English only, for development) |
| `--skip-gen` | Skip running gen_redirects.py (use existing configs) |
| `--no-api-copy` | Skip copying API docs to localized sites |
| `--skip-api` | Reuse existing API metadata in content/api, ~30-40% faster (local markdown iteration only, requires `--serve`/`--lang`; never for testing/CI/CD/releases) |
| `--permissive` | Don't treat English DocFX warnings as build failures (for local iteration; full/CI builds stay strict) |
| `--sync` | Copy English over missing/outdated translations for a local build. Fallback copies only: never commit them. The translation status file is not touched |
| `--warnings-report PATH` | Write a markdown summary of the DocFX warnings per built language to `PATH` (CI appends it to the job summary); written even when the build fails |

## What the Build Script Does

1. **Generates DocFX configurations** - Runs `gen_redirects.py` to create `docfx.json` for each language
2. **Generates language manifest** - Creates `metadata/languages.json` for runtime language switching
3. **Syncs content** - Copies English source to `localizedContent/en/`. For other languages, only shared directories (assets, api) are synced by default: the translations themselves are committed by the automated translation workflow (see [Translating Content](#translating-content)). Use `--sync` to copy English over missing/outdated translations for a local build; those fallback copies must never be committed, and the translation status file is left alone.
4. **Normalizes DocFX alerts** - Runs `normalize-localized-alerts.py` on each non-English language as a safety net that repairs collapsed Note/Tip/etc. alerts in translator output before building (see [DocFX Alerts and Translations](#docfx-alerts-and-translations))
5. **Stabilizes heading anchors** - Runs `normalize-localized-heading-anchors.py` on each non-English language to inject English-slug bookmark anchors before translated headings, so `#anchor` cross-references resolve even when the heading text is translated (see [Bookmark Links and Translations](#bookmark-links-and-translations))
6. **Builds documentation** - Runs DocFX for each requested language
7. **Fixes API docs** - Patches xref links in generated API documentation
8. **Copies API docs** - Shares English API docs with localized sites
9. **Injects SEO tags** - Adds hreflang and canonical tags to HTML files
10. **Generates SWA config** - Creates `staticwebapp.config.json` for Azure Static Web Apps routing
11. **Generates the sitemap index** - Runs `gen_sitemap_index.py` last, once every per-language sitemap exists, to write the site-wide sitemap index and `robots.txt`

# Continuous integration

Every pull request against `main` (and every push to `main`) runs the workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).
The deploy step waits for all checks, so a failing check blocks both the production deploy and the PR preview site.

| Job | What it runs | Fails when |
|-----|--------------|------------|
| Lint build scripts | `./run scripts check`: ruff, ruff format, mypy `--strict` on the qualified Python sources (see `pyproject.toml`); shellcheck and shfmt on `run` and `build_scripts/run_scripts/*.sh` | any lint, type, or formatting finding |
| Doctest C# code blocks | `./run doctest validate` always; `./run doctest` (compile, run, and compare `**Output**` blocks) when a te CLI is available, see below | malformed annotation; with te: compile error, runtime error, or output mismatch |
| Build Documentation | `python build-docs.py --all --skip-gen --warnings-report build-warnings.md` on Windows, uploads `_site`; the per-language DocFX warning report goes to the job summary | DocFX build failure or English DocFX warnings |
| Check links | `python build_scripts/check_links.py validate stats` against the built `_site` | any broken **internal** link: missing file, missing anchor, or an old root-style path that no longer redirects on the live site |
| Deploy to Azure | Azure Static Web Apps upload | only after all of the above pass |

**External links are warnings only.**
The link check fetches every unique external URL once, but a bad status or a network error on a third-party site never fails the run:
the site is outside our control, and outages, bot-blocking, and link rot should not stop docs from shipping.
The full report, including the list of external URLs to verify by hand, is attached to the job summary of the "Check links" job.
Fix or remove genuinely dead external links as part of normal maintenance.

**Translation build warnings are visible but not blocking.**
Only English DocFX warnings fail the build; the es and zh builds are machine translations (Translated) and may carry warnings such as broken bookmarks or missing includes.
The "Build Documentation" job summary lists every DocFX warning per language, so translation problems can be spotted and fed back without blocking a deploy.

**Executing the doctests needs the te CLI.**
The CLI download is gated behind sign-in, so the workflow cannot fetch it from a public URL.
Set the repository secret `TE_CLI_DOWNLOAD_URL` to a direct download URL for `te-linux-x64.tar.gz` (for example a private blob with a SAS token);
the doctest job then installs it and runs the full `./run doctest`.
Without the secret, the job validates the annotations only and posts a notice.
Use a te build aligned with the current Tabular Editor 3 release, otherwise the compare step reports false drift.

Run the same checks locally before pushing: `./run scripts check`, `./run doctest`, and `./run build` followed by `./run check-links`.

# Project Structure

```
/
├── .github/workflows/
│   ├── deploy.yml             # Build and deploy the site
│   └── translate.yml          # Automated translation workflow (Translated), see Translating Content
├── build-docs.py              # Main build script
├── run                        # Task runner for common dev tasks (see build_scripts/run_scripts/README.md)
├── build_scripts/             # Helper scripts
│   ├── check_links.py         # Dead-link checker for the generated _site
│   ├── config_loader.py       # Shared configuration loader for build scripts
│   ├── csharp_doctest.py      # Validates annotated C# code blocks in docs against the te CLI
│   ├── gen_languages.py       # Generates language manifest
│   ├── gen_redirects.py       # Generates docfx.json configs
│   ├── gen_sitemap_index.py   # Post-processes the English sitemap; generates the sitemap index
│   ├── gen_staticwebapp_config.py     # Generates Azure Static Web Apps routing config
│   ├── inject_seo_tags.py     # Adds hreflang and canonical tags to built HTML
│   ├── normalize-localized-alerts.py  # Repairs collapsed DocFX alerts in translations (safety net)
│   ├── normalize-localized-heading-anchors.py  # Injects English-slug bookmark anchors into translations
│   ├── sync-localized-content.py      # Syncs English content into localized build dirs (local builds)
│   ├── translate-content.py           # Submits changed English content to Translated, verifies and writes the translations
│   ├── te_script_runner.py    # Runs C# snippets against a throwaway model via the te CLI
│   ├── test-fixtures/         # Fixtures for the build-script tests
│   └── run_scripts/           # ./run subcommand scripts and shared lib.sh (see its README)
├── content/                   # English source content (tracked in git)
│   └── _ui-strings.json       # English UI strings (header, footer, banners)
├── localizedContent/          # Build directories for all languages
│   ├── en/                    # English build (generated, gitignored)
│   └── {lang}/                # Translated content
│       ├── .translation-status.json  # Per-file translation bookkeeping, owned by translate-content.py (tracked)
│       ├── content/           # Translated markdown and UI strings (tracked)
│       │   └── _ui-strings.json  # Translated UI strings for this language
│       └── docfx.json         # Generated config (gitignored)
├── metadata/
│   ├── build-config.json      # Content/shared dirs and the `translation` section (environments, sources, passthrough)
│   ├── languages.json         # Language manifest (generated)
│   ├── language-metadata.json # Language display names, RTL flags and translatedLocale
│   └── redirects.json         # URL redirects (server 301s and client meta-refresh)
├── docfx-template.json        # Base DocFX configuration template
├── pyproject.toml             # ruff/mypy configuration for the checked build scripts
├── templates/                 # DocFX templates
└── _site/                     # Generated output
    ├── en/
    ├── es/
    └── ...
```

# Adding a New Language

1. Create `localizedContent/{lang}/content/` folder (e.g., `fr/content/`)
2. Add the language entry to `metadata/language-metadata.json` with name and nativeName
3. Add translated `.md` files to the content subdirectory
4. Add a translated `_ui-strings.json` to the content subdirectory (see [Translating UI Strings](#translating-ui-strings) below). If no translation is provided, an automatic fallback will be generated.
5. Run `python build-docs.py --all` to generate configs and build. Language will be added dynamically to language picker.

> **Note:** English content from `content/` is automatically copied to `localizedContent/en/content/` during build. For other languages, translations arrive as review PRs from the automated translation workflow (see [Translating Content](#translating-content)); add `"translatedLocale"` (e.g. `"fr-FR"`) to the language's entry in `metadata/language-metadata.json` so it is picked up (the first run submits every scoped file for the new language, so start with `--limit`). Shared directories (assets, api) are always synced from English. To use English as fallback for missing/outdated translations during local development, add the `--sync` flag; never commit those copies.

# Translating Content

Translations are produced by [Translated](https://translated.com)'s AI translation service through the TranslationOS API (`POST /translate/ai`, service type `AI`) and arrive as review PRs from the `localization` branch, driven by `.github/workflows/translate.yml` and `build_scripts/translate-content.py`. The endpoint is synchronous: each request returns the translation in its response (billed per character), so a run translates, verifies and writes every file in one pass - nothing is pending between runs and there is nothing to poll or cancel. English in `content/` is the only authored source. When the English of a translated file changes, only the changed blocks are translated again (see [Segment-level updates](#segment-level-updates)). Hand edits to `localizedContent/{lang}/content/` - on the translation branch or on `main` - are kept, except in blocks whose English changes and in files that are translated as a whole again; pin a file to keep it entirely (see [Runbook](#runbook)).

## Scope and configuration

The `translation` section of `metadata/build-config.json` defines what is translated and where:

- **`sources`** - globs relative to `content/`: every `**/*.md` (including the sidebar `toc.md` files), `404.html`, `getting-started/app/**/*.html`, `toc.yml` and `_ui-strings.json`. Files under the shared directories (`assets`, `api`) are always skipped.
- **`passthrough`** - `whats-new/**/*.html` and `security/third-party-notices.md`. These files are not translated: every run copies them from English byte-for-byte when their hash differs (or the target is missing) and records them in the status file with status `copied`. A passthrough pattern takes precedence over `sources`, so a file matched by both is copied, never translated.
- **`environments`** - the two endpoints the script can talk to: `sandbox` is `https://api-mt.sandbox.translated.com/v2/` and `production` is `https://api-mt.translated.com/v2/` (AI translation lives on the dedicated `api-mt.*` hosts, not the classic `api.*` hosts), both with service type `AI`. `TRANSLATED_ENV` selects which one is active (see below). Note: the sandbox account has no AI-enabled service type (its only type, `economy`, is human-only), so sandbox runs fail at the first submission - production is validated locally with `--limit`/`--file` instead.
- **`segmentDiff`** - `enabled` (default `true`) turns on [segment-level updates](#segment-level-updates); `maxChangedRatio` (default `0.8`) sends a file whole when its changed text exceeds that share of its translatable text; `contextSegments` (default `2`) sends unchanged English blocks with each segment-level update as untranslatable context: `n` sends up to `n` translatable blocks on each side of a changed block, `-1` every unchanged translatable block of the page, `0` none. Translated does not bill context, so the billed characters are the changed units only. The `TRANSLATED_CONTEXT_SEGMENTS` variable overrides it.
- **`sandboxLimits`** (`maxFilesPerRun`: 20, `maxCharsPerRun`: 200000; see [Sandbox caps](#sandbox-caps)).
- **`instructions`** - file-level notes attached to every order as context for the translation. Glossaries and do-not-translate lists are configured by Translated on the service type itself, not per request.

Every target language folder needs a `translatedLocale` (`es-ES`, `zh-CN`) in `metadata/language-metadata.json`. A run checks this up front and fails with the list of missing locales before submitting anything.

## Environment variables

| Variable | Where it lives | Meaning |
|----------|----------------|---------|
| `TRANSLATED_API_KEY` | repository secret / your shell | API key for the active environment. |
| `TRANSLATED_ENV` | repository variable / your shell | `sandbox` or `production`; selects the entry of `translation.environments` to use. There is no default: every network action (`--run`, `--probe`) refuses to run while it is unset or unknown. |
| `TRANSLATED_CONTEXT_SEGMENTS` | repository variable / your shell | Overrides `translation.segmentDiff.contextSegments` (unchanged blocks sent as context on each side of a change; `-1` = whole page, `0` = none). A value that is not an integer stops the run. |
| `TRANSLATED_SERVICE_TYPE` | repository variable / your shell | Overrides the environment's `serviceType` (both environments default to `AI`); run `--probe` to list the account's service types. |

Offline actions (`--plan`, `--self-test`, `--dump-orders`, `--baseline`, `--migrate-blobs`) need neither variable nor key. Before any network call the script prints the resolved environment, base URL and service type - read that line before you continue.

## Command-line reference

`python build_scripts/translate-content.py <action> [options]`. Exactly one action per invocation:

| Action | What it does | Network |
|--------|--------------|---------|
| `--plan` | Print what would happen per language: missing/outdated files to submit (outdated files updated from changed segments show `changed` with their changed/total units and characters; files sent whole instead show the reason), recorded failures, pinned and unscoped entries, orphans, passthrough copies, character counts. | no |
| `--run` | Translate missing/outdated files (one synchronous request per file and language), repair and verify each response against its English source, write the translations, copy passthrough files, delete orphaned translations - what CI runs. | yes |
| `--baseline` | Seed the status file from the existing translations: accept those that verify (after repair) and mark only the unrepairable ones untranslated (see [Baseline](#baseline)). | no |
| `--migrate-blobs` | Record `sourceBlob` for status entries that have only a `sourceHash`: the git blob of the English version whose content hashes to `sourceHash` (current file first, then history). Passthrough files are skipped. Prints per language how many were recorded, already valid and not found. Run it once after a `--baseline`; a run also finds the version on the fly when `sourceBlob` is missing. | no |
| `--merge-status OURS THEIRS` | Rebuild each status file after the translation branch `THEIRS` was merged into `OURS`: an entry the branch added, changed or removed since the merge base comes from the branch, every other entry from `OURS`. The workflow runs it after folding the translation branch in, because the text merge (`-X theirs`) resolves conflicting hunks of the JSON from the branch, so entries the branch only carries in an older state would overwrite newer ones from `main`. | no |
| `--apply-renames FROM TO` | Move each language's translation of an English file renamed between commits `FROM` and `TO` (git rename detection under `content/`) to the new path and rekey its `files` and `failures` entries. When a translation already exists at the new path, it's kept and the old translation is left for the next run to remove as an orphan. Without it, the next run deletes the translation at the old path as an orphan and translates the page again at the new path. | no |
| `--self-test` | Offline test suite: identity round-trip over the whole corpus, segmentation round-trip over every Markdown source, verifier/repair and segmentation fixtures, and fake-client end-to-end `--run`s in temporary mini repos (segment-level updates run in a temporary git repository). Exits 1 on any failure; the `pull_request` dry-run job runs it on PRs that touch the translation script or its config, and every `translate` run starts with it. | no |
| `--probe` | Fetch the account's service-type names and language list, print them, and check `sourceLocale`, every `translatedLocale` and the resolved service type against them (exit 1 with the closest matches on a mismatch). | yes |
| `--dump-orders DIR` | Build the exact `/translate/ai` request bodies through the same code path as `--run` and write them to `DIR/{lang}/{rel}.json` (`{rel}.partN.json` for an update split over several requests) plus `DIR/summary.json` (counts, characters, environment). Nothing is sent and the status file is not modified. | no |

Options:

| Option | Meaning |
|--------|---------|
| `--lang X` | Restrict to one language (repeatable). |
| `--file GLOB` | Restrict to files matching a glob relative to `content/` (repeatable). |
| `--limit N` | Submit at most N files per language (`--plan` output honours it too). |
| `--force` | Treat the files matched by `--file`/`--limit` as outdated even when they are current. With neither filter it means the whole corpus. |
| `--retry-failed` | Re-plan files whose recorded failure is at the current source hash (otherwise they are skipped until the English source changes). |
| `--lenient` | Write deliveries even when verification finds problems - except empty or otherwise unusable text, which is never written, and `toc.yml`/`_ui-strings.json` deliveries, which are always rejected on problems. For local inspection only; the workflow never passes it. |
| `--allow-unbounded` | Lift the sandbox caps. The workflow never passes it. |
| `--report PATH` | Write the Markdown run report (used as the PR body). |
| `--keep-rejected DIR` | With `--run`: save every billed delivery that fails verification to `DIR/{lang}/{rel}.json` (the order, the response and the problems), so it can be repaired by hand instead of bought again. The workflow passes it and uploads the directory. |
| `--baseline-ref REF` | With `--baseline`: hash the English sources at this git ref (via `git show`) instead of the working tree. The ref must resolve to a commit, otherwise the run exits 1. |
| `--overwrite-baseline` | With `--baseline`: allow overwriting a status file that already has `files` entries. |
| `--repair-existing` | With `--baseline`: also write the repaired text of existing translations that the repair step had to fix (fences, inline code, markers, link targets, HTML attributes restored from English). Without it only the status file changes. |

## How a run works

1. **Plan.** Each English file's SHA-256 (line endings normalized) is compared with the entry in `localizedContent/{lang}/.translation-status.json`. Missing and outdated files are submitted. Files with `"manual": true` are skipped and reported as *pinned*. Files whose delivery failed verification at the current source hash are skipped until `--retry-failed` or `--force`; a file whose request failed is planned again. Status entries that are neither in `sources`, `passthrough` nor orphans are reported as *unscoped* and dropped. Translations whose English source no longer exists (*orphans*) are deleted - only when no `--file`/`--limit` filter is active. An outdated file is updated from changed segments when it can be (see [Segment-level updates](#segment-level-updates)); missing and untranslated files, `--force`, HTML files and the fallbacks listed there are sent whole.
2. **Translate.** One synchronous `POST /translate/ai` request per file and language: a file sent whole goes as a single `translatable` segment, a segment-level update as one segment per changed unit (with `target_language`, `content_type` and `service_type`) and the response carries the translation and the billed character count. The endpoint accepts at most 128 segments per request (`MAX_CONTENT_ITEMS`), so a segment-level update with more is split over several requests: runs of adjacent blocks stay in one request, and a run longer than the limit is cut, with up to `contextSegments` neighbouring blocks repeated as context on each side of the cut. Every request has an `x-idempotency-id`, reused on retries, so the same content is never billed twice. 408, 425, 429 and 5xx answers and network errors are retried up to three times: after the `Retry-After` time when the answer has one, otherwise after a jittered 1-2, 2-4 and 4-8 seconds (at most 60 seconds). Markdown and the JSON-shaped payloads are sent as `text/plain` (the endpoint rejects `text/markdown`); `toc.yml` is sent as a JSON map of its `name` values so hrefs never reach the translator; in `_ui-strings.json` every `{name}` placeholder is encoded as `{{name}}` and decoded on delivery. In Markdown every fenced code block and inline code span is replaced by a `{{fN}}` / `{{cN}}` placeholder before sending (the service keeps placeholders intact, but rewrites backticks as quotation marks such as «...» or “...”), so code is never sent and never billed. On delivery each placeholder is replaced by its code again and quotation marks the service put around a placeholder are dropped; a missing, repeated or unknown placeholder rejects the delivery. The status file is saved after every file, so an interrupted run never loses the record of a translation that was already billed and written. A failed request records its file under `failures` with the API error (`"request": true`) and the run continues with the next file, exiting 1 at the end; nothing was billed, so the next run sends the file again. When a later request of a split update fails, the earlier requests were billed: the file is recorded as a failed segment update instead, and it waits for `--retry-failed`, which sends it whole. A rejected key (401 or 403) stops the run at once and records nothing for the file, with a message that names the `TRANSLATED_API_KEY` secret.
3. **Repair, then verify.** Every delivery is compared with its English source. Whatever can be aligned positionally is restored from English rather than trusted: fenced code blocks (fence lines and bodies), inline code spans, alert and include markers (`[!NOTE]`, `[!include]`), link targets, HTML `href`/`src` attributes, the BOM and the line-ending style, and every frontmatter key except `title`/`description`, which take the translated value (quoted when YAML needs it). Inline code spans, markers, link targets and attributes that are the English values in a different order are left as delivered: the translation moved them with the words around them. What cannot be aligned is a verification problem: heading count differs; fence, marker or link counts differ; HTML tag set differs; JSON key set or per-key placeholder set differs; a `toc.yml` key is missing or a value contains a newline; the source has frontmatter and the delivery does not; or the delivered text is identical to the English source. The one exception is inline code the translation added: when a delivery has more backtick spans than English, it is still written with the spans as delivered and the drift is reported as a *warning* (`inline code spans 57 -> 59 (missing [], added [...])`), not as a problem. MT routinely adds a backtick pair around a word like `true` or a variable name; rejecting the delivery would resubmit (and bill) the whole page for one span. Fewer spans than English is a problem: the code was lost. The report says what was repaired (`repaired: n fences, m inline code, k markers, j links`) and lists the files written with warnings.
4. **What "failed" means.** A delivery with problems is *not* written: the existing translation stays untouched, the file is recorded under `failures` in the status file (with the reasons), listed in the report, and not resubmitted until the English source changes or `--retry-failed`/`--force` is given. The delivery was billed: with `--keep-rejected` it is saved for a manual repair. `--lenient` (local inspection only) writes it anyway, except that empty or otherwise unusable text is never written and `toc.yml`/`_ui-strings.json` deliveries are never written leniently. Warnings are not failures: a delivery whose only finding is added inline code is written and recorded `translated` like a clean one, and listed under *written with warnings* in the report so the reviewer can check the spans; `--baseline` likewise accepts such existing translations as current.
5. **Commit and PR.** The workflow commits `localizedContent` to the target branch and opens the PR, or comments the run report on the open one - also when the translate step itself exited 1 (a failed request), in which case the PR body says so and whatever was translated is still reviewable. Production runs use `localization`; sandbox runs use `localization-sandbox` and open a *draft* PR titled "New translations (sandbox - do not merge)" labelled `sandbox`. The report shows, per language, the files translated, repaired (per kind), written with warnings, copied, failed and removed, plus submitted and billed character counts. `deploy.yml` builds a `localization` PR only when a review is requested, so review it, request a review to get a preview build, then merge.

## Segment-level updates

When the English of a translated file changes, the run diffs the English the translation was made from against the current English and sends only what changed:

| File | Unit | Kept from the translation | Sent | Taken from English |
|------|------|---------------------------|------|--------------------|
| Markdown | block (see below), plus frontmatter `title` and `description` | unchanged and moved blocks, blocks whose only change is inline code, a marker, a link target, the list number or the heading level (those parts taken from the new English), unchanged `title`/`description` | changed and new blocks, changed `title`/`description` | changed fenced code, HTML comments, table separator rows, include-only lines, xref-only list items, URL-only lines |
| `_ui-strings.json` | key | unchanged values | changed and new keys | non-string values; removed keys are dropped |
| `toc.yml` | `name` value, matched with its `href` | unchanged and moved entries | changed and new names | hrefs and structure (as for whole files) |

A Markdown body is split into blocks: a blank line ends a block; a heading, thematic break (`***`) or table row is a block of its own; a list item, a `> [!` alert, a fenced code block and an HTML comment start a new block (`build_scripts/translation_segments.py`). The English version the translation was made from is the git blob recorded in the status entry (`sourceBlob`); its content must hash to `sourceHash`, otherwise the version is looked up by `sourceHash` in the file's git history. The translation must split into the same sequence of block kinds as that English version (it *aligns*); then block *i* of the translation is the translation of block *i* of that English, and unchanged blocks are copied from it with their blank lines. Each copied block is repaired against its own English block only. For a block whose only change is inline code, a marker, a link target, the list number or the heading level, the list marker and heading marks are taken from the new English, and each old English value is replaced by the new value at the same position in the English, wherever the translation placed it; when the old values are ambiguous or the translation lacks one of them, the block is translated. Bookmark anchors that a local build injects before headings (`data-loc-xref`) are removed before the translation is split.

Each delivered block is repaired and verified like a whole file (fences, inline code, markers, link targets) and must come back as exactly one block of the same kind: a block split by a blank line, a heading delivered as text or a changed heading level is a problem; a changed list marker and the English indentation are restored. The rebuilt page must have the English fence and heading counts and align with the current English, so the next update can diff it again. When nothing translatable changed (fenced code, a removed block or key, or only code, link targets, list numbers and heading levels as above), the file is rebuilt without a request. The written file records the new `sourceHash` and `sourceBlob`; a rejected file keeps both, so the next run diffs from the same version.

A file is sent whole instead, with the reason in `--plan` and in the report (*translated as a whole file instead of changed segments*), when:

- the English version the translation was made from is not in git (`English version of the translation not found in git`);
- the translation does not align with it (`unaligned`), for example after a hand edit that added or removed a paragraph;
- the translation does not verify against it (`existing translation does not verify against its English`), for example a link or heading missing in the translation;
- the translation is the English text (`existing translation is the English text`), for example an English fallback copy left by a local `build-docs.py --sync`;
- the changed text exceeds `segmentDiff.maxChangedRatio` of the file's translatable text (`mostly changed`);
- `--retry-failed` retries a file whose segment-level update failed (`retry of a failed segment update`).

`data[]` of a segment-level response is mapped by position: one entry per sent segment, or one per translatable segment. An echoed `id` must match the segment sent at that position, otherwise the file fails.

## The workflow (`translate.yml`)

Two jobs:

- **`dry_run`** runs on pull requests that touch the workflow, `translate-content.py`, `translation_segments.py`, `config_loader.py`, `build-config.json` or `language-metadata.json`. It checks out the PR head with full history (the plan reads the English versions the translations were made from) and runs `--self-test`, `--plan` and `--dump-orders` (uploaded as an artifact, appended to the job summary). It is fully offline: it never talks to the API, never pushes and never opens a PR. Real sandbox validation is done locally before the PR (see [Local use](#local-use)).
- **`translate`** runs on `workflow_dispatch` always, and on a nightly schedule (03:00 UTC) only when the repository variable `TRANSLATED_ENV` is `production`. One scheduled run collects every English change merged that day, so a paragraph edited in several PRs is translated (and billed) once; dispatch the workflow to translate sooner. Until `TRANSLATED_ENV` is `production` the schedule is inert, and a missing key or environment produces a warning, not a red run. Dispatch inputs: `mode` (`translate` | `probe` | `dry-run`), `target_branch` (default empty = auto: `localization` when `TRANSLATED_ENV` is `production`, `localization-sandbox` otherwise; an explicit `localization` is refused outside production in `translate` mode; any other name must start with `localization-`, so the bot can never push to `main` or a feature branch), `limit`, `force`, `file` and `retry_failed` (re-plan files whose recorded failure is at the current source hash). A sandbox dispatch must set `limit` or `file`, because the [sandbox caps](#sandbox-caps) refuse an unbounded run. The job first merges the open translation branch into main's tree (after deleting a stale branch whose PR was already merged or closed) and rebuilds the status files entry by entry with `--merge-status`; a translation branch that cannot be merged stops the run with an error instead of silently continuing from `main`. It then runs `--self-test`, then `--run --limit <limit> [--force] [--file <glob>] [--retry-failed] --report ... --keep-rejected ...` (35-minute step timeout, below the job's 45, so a slow run fails the step and the later steps still run), then pushes and opens or updates the PR. The push and PR steps also run when the translate step failed or the run was cancelled, so translations that were already billed and written are committed, with a note in the PR body. Before the push, this run's translations are saved as `translations.patch` (apply with `git apply`): if the push is rejected, for example because a reviewer pushed to the branch during the run, the patch in the artifact still holds them. In `probe` mode it runs `--probe` only. In `dry-run` mode it runs `--plan` and `--dump-orders`; nothing is submitted, committed or pushed (the AI endpoint bills synchronously, so a run that is never pushed would be paid for and then re-billed by the next real run). The report, `translations.patch` and the rejected deliveries are always uploaded as an artifact, and the report is appended to the job summary.

Secrets and settings: `TRANSLATED_API_KEY` (repository secret; the key of the environment `TRANSLATED_ENV` names), `TRANSLATED_ENV`, `TRANSLATED_SERVICE_TYPE` and `TRANSLATED_CONTEXT_SEGMENTS` (repository variables), *Allow GitHub Actions to create and approve pull requests* enabled under Settings > Actions > General, and *Automatically delete head branches* enabled under Settings > General. The `translate` job runs with `contents: write`, `pull-requests: write` and `issues: write` (the last one creates the `sandbox` label).

## Sandbox caps

With `TRANSLATED_ENV=sandbox` a run refuses (with the counts) to submit more than `sandboxLimits.maxFilesPerRun` files or `maxCharsPerRun` characters, and requires `--limit` or `--file`, unless `--allow-unbounded` is given. Translated blocks sandbox keys for excessive use, so keep sandbox runs small. Sandbox output is throwaway test translation: never merge a sandbox PR and never commit sandbox translations from a local run. (Currently moot: the sandbox account has no AI-enabled service type, so a sandbox `--run` fails at the first submission; the caps stay as a guard for when Translated enables one.)

## Local use

```bash
python build_scripts/translate-content.py --self-test                       # offline checks (no key)
python build_scripts/translate-content.py --plan                            # what would be sent, and how many characters
python build_scripts/translate-content.py --dump-orders /tmp/orders         # the exact request bodies; nothing is sent
export TRANSLATED_ENV=production TRANSLATED_API_KEY=...                     # PowerShell: $env:TRANSLATED_ENV = "production"
python build_scripts/translate-content.py --probe                           # key, endpoint, locales and service type (read-only)
python build_scripts/translate-content.py --run --force --limit 1 --file "features/toc.md" --lang es --report r.md   # one real (billed) file
python build_scripts/translate-content.py --run --report r.md               # what CI does: translate everything missing/outdated
python build_scripts/translate-content.py --baseline --baseline-ref <sha> --overwrite-baseline --lang es   # (re)seed the status file, see Baseline
```

Local runs use the production account (the sandbox has no AI-enabled service type), so every `--run` is real, billed translation. Inspect the result with `git diff --stat localizedContent`, then either commit it through a normal PR or discard it with `git checkout -- localizedContent` - a discarded translation is bought again the next time CI translates that file.

## Baseline

`--baseline` was used once when migrating from the previous provider, and is the way to (re)seed a status file. For every scoped source with an existing translation it runs the same repair-then-verify step a delivery goes through, between English and the existing translation: translations that verify, or whose problems the repair step can fix (fences, inline code, markers, link targets, HTML attributes restored from English), are recorded as `translated` at the English hash; only unrepairable ones are recorded as `untranslated` with an empty hash and the reason is printed, so they are submitted on the first run; missing targets are `untranslated`. By default the repaired text is *not* written - the file is accepted as it is and only the status file changes; pass `--repair-existing` to write the repaired text as well. The English hash is taken from `--baseline-ref REF` when given (via `git show`, so pages edited since that ref are re-translated on the first run); the ref must resolve to a commit or the run exits 1. Unscoped entries are dropped and passthrough entries are left alone. It refuses to run when the status file already has `files` entries unless `--overwrite-baseline` is given, and prints a per-language summary including the files it marked outdated and why. Existing translations whose only finding is added inline code are accepted as current too (printed as `warning` lines and counted as *accepted with inline-code warnings*), for the same reason such deliveries are written: resubmitting a whole page for one backtick pair is not worth it.

## Status file

`localizedContent/{lang}/.translation-status.json` is owned by `translate-content.py` and committed with the translations. It holds `language`, `sourceBaseline`, `files` (per file: `sourceHash`, `sourceBlob` = the git blob of that English version when it is in git, `status` = `translated` | `untranslated` | `copied`, and optionally `"manual": true`), `failures` (present only when non-empty), and `summary` (counts including `copied`, `pinned`, `failures`). `build-docs.py --sync` reads it but never writes it. (A legacy `pendingJobs` section from the earlier asynchronous flow is dropped on the next run; the AI endpoint leaves nothing pending.)

## Runbook

- **Fix a translation.** While the translation PR is open, push the fix to its branch (`localization`); the next run merges that branch before doing anything else, so the fix survives. After the PR is merged, edit the file on `main` through a normal PR. Either way the fix is kept until the English of that block changes. A fix that adds or removes a block makes the file unaligned, so its next English change sends the whole file; pin the file to keep such a fix.
- **Pin (skip) a file.** Add `"manual": true` to the file's entry in `localizedContent/{lang}/.translation-status.json`. Pinned files are reported and never submitted or overwritten; remove the flag to hand the file back to the workflow.
- **Re-translate one file.** Dispatch `translate.yml` with `force=true` and `file=features/dax-query.md` (and `limit` as needed), or locally: `python build_scripts/translate-content.py --run --force --file "features/dax-query.md" --lang es --report r.md`. Local runs use whatever `TRANSLATED_ENV` says; only commit output from production.
- **A file failed.** The report and the `failures` entry list the reasons (for example "heading count differs" or "delivered content identical to source"). Usually the English source has a structure the translator cannot preserve: fix the English, and the changed hash resubmits the file on the next run (or use `--retry-failed` to try again unchanged). If the delivery is acceptable despite the problems, fetch it locally with `--run --force --file <rel> --lang <lang> --lenient --report r.md`, review the written file, and commit it through a normal PR.
- **Go live on production.** Both environments default to service type `AI` in `build-config.json`; set the repository variable `TRANSLATED_SERVICE_TYPE` only to override it. (1) Set the `TRANSLATED_API_KEY` secret to the production key. (2) Confirm the key, the locales and the `AI` service type locally first: `TRANSLATED_ENV=production TRANSLATED_API_KEY=<prod key> python build_scripts/translate-content.py --probe` (read-only; in PowerShell set `$env:TRANSLATED_ENV` and `$env:TRANSLATED_API_KEY` first), optionally followed by a one-file billed test run (see [Local use](#local-use)). (3) Set the repository variable `TRANSLATED_ENV` to `production`; from now on the nightly schedule is live. (4) Dispatch `translate.yml` with `mode=probe` to confirm the same from the workflow's secrets and variables. (5) Dispatch `mode=translate` with `limit=3`, `force=true`, `file=features/toc.md` and `target_branch` empty (auto = `localization`) for the first reviewed PR; request a review to get a preview build, merge. (6) Let the nightly schedule take over; watch the first couple of runs.
- **Stale-branch cleanup.** Before merging the translation branch into its tree, the workflow checks whether the branch tip is already contained in `main` or its PR is merged or closed (`gh pr list --head <branch> --state merged` / `--state closed`). Closing the translation PR - merged or not - marks the branch stale: the next run deletes the remote branch and starts from `main`, so a squash-merged translation PR never produces an empty follow-up PR (*Automatically delete head branches* makes this the normal path). Translations that lived only on that branch are lost with it, so those files are retranslated (and billed again) on the next run. To keep unmerged translations, leave the PR open or reopen it before the next run.

# Bookmark Links and Translations

When linking to a specific heading within a page (e.g., `#my-heading`), DocFX auto-generates the anchor ID from the heading **text**. Because translation changes that text, the generated anchor changes per language (`#model-io` becomes `#es-del-modelo`, etc.), so a hardcoded English `#anchor` link breaks in every translated page and DocFX logs an `InvalidBookmark` warning. English builds stay clean because the anchors match there.

## Automatic anchor stabilization (the build handles this)

`build_scripts/normalize-localized-heading-anchors.py` neutralizes this whole class of warning automatically. For each localized page it reads the matching English source, computes each heading's English slug, and injects a hidden bookmark anchor carrying that slug immediately before the corresponding translated heading:

```markdown
<a id="model-io" data-loc-xref></a>
## E/S del modelo
```

DocFX accepts the injected `id` as a valid bookmark, so `#model-io` resolves and the link lands on the right section while the heading keeps its translated text. Headings are aligned to the English source positionally; this is safe because the translation script rejects deliveries whose heading count differs from the English source. If the heading counts differ anyway (a stale or hand-edited translation), the file is skipped and reported rather than risk a misaligned anchor. The script is idempotent (it strips its own `data-loc-xref` anchors before recomputing) and never modifies English.

The build runs it automatically for each non-English language before DocFX (step 5 of [What the Build Script Does](#what-the-build-script-does)). You can also run it manually after merging a translation PR:

```bash
python build_scripts/normalize-localized-heading-anchors.py            # all languages
python build_scripts/normalize-localized-heading-anchors.py --dry-run  # preview without writing
python build_scripts/normalize-localized-heading-anchors.py --check    # exit 1 if changes are needed (CI)
python build_scripts/normalize-localized-heading-anchors.py es         # a single language
```

## Authoring guidance

- **Prefer the bracketed link form** `[text](xref:uid#anchor)` over the bare `@uid#anchor` autolink. The closing `)` delimits the anchor, so trailing punctuation in any language can never leak into it.
- **For a rename-proof anchor**, add an explicit `<a name="..."></a>` tag above the heading. Translators and machine translation leave HTML `name` attributes alone (and the translation script restores HTML attributes from English), so the anchor stays stable across all languages *and* survives English heading renames — unlike an auto-generated slug. Only add these to headings actually linked to; there is no need to add them everywhere.

  ```markdown
  <a name="my-heading"></a>
  ## My Heading
  ```

# DocFX Alerts and Translations

DocFX renders styled alert boxes (Note, Tip, Important, Warning, Caution) from a two-line blockquote where the marker stands alone on the first line:

```markdown
> [!NOTE]
> Your note text here.
```

Some translation exports collapse the two lines into one when an alert like this is nested inside a list item, producing `> [!NOTE]> Your note text here.`. DocFX requires the marker to be alone on its line, so the collapsed form is downgraded to a plain `<blockquote>` — losing the styled box — and the build logs an `invalid-note-section` warning. Only list-nested alerts are affected; top-level alerts round-trip unchanged.

`build_scripts/normalize-localized-alerts.py` repairs this by splitting the collapsed form back into two lines, preserving the original indentation so the alert stays inside its list item. It is a safety net for translator output: the translation script already restores alert markers from English, but older translations and hand edits can still carry the collapsed form. It is idempotent and only rewrites the exact collapsed pattern (text inside fenced code blocks is left untouched), so it is safe to run repeatedly.

The build runs it automatically for each non-English language before DocFX (step 4 of [What the Build Script Does](#what-the-build-script-does)). You can also run it manually after merging a translation PR:

```bash
python build_scripts/normalize-localized-alerts.py            # fix all languages
python build_scripts/normalize-localized-alerts.py --dry-run  # preview without writing
python build_scripts/normalize-localized-alerts.py --check    # exit 1 if fixes are needed (CI)
python build_scripts/normalize-localized-alerts.py es         # fix a single language
```

# Translating UI Strings

The `_ui-strings.json` file controls the text of site-wide UI elements that are not part of the documentation content itself: the header navigation, header buttons, footer text, and the AI translation warning banner. These strings are applied at runtime by the JavaScript bundle for non-English pages.

The English source is at `content/_ui-strings.json`. For existing languages the translated file `localizedContent/{lang}/content/_ui-strings.json` is produced by the automated translation workflow like any other source file (see [Translating Content](#translating-content)): the run encodes `{placeholder}` tokens so the translator leaves them alone and rejects a delivery whose key set or placeholders differ from English. For a new language you can also seed the file by hand with the same keys and translated values.

If a key is missing from a language's file, or no `_ui-strings.json` exists at all, the English value is used as fallback.

## Available Keys

| Key | English value | Element |
|-----|--------------|---------|
| `aiTranslationWarning` | `This content has been translated by AI...` | Warning banner shown on translated pages |
| `header.nav.pricing` | `Pricing` | Header nav link |
| `header.nav.download` | `Download` | Header nav link |
| `header.nav.learn` | `Learn` | Header nav link |
| `header.nav.resources` | `Resources` | Header nav dropdown toggle |
| `header.nav.blog` | `Blog` | Resources dropdown item |
| `header.nav.newsletter` | `Newsletter` | Resources dropdown item |
| `header.nav.publications` | `Publications` | Resources dropdown item |
| `header.nav.documentation` | `Documentation` | Resources dropdown item |
| `header.nav.supportCommunity` | `Support community` | Resources dropdown item |
| `header.nav.contactUs` | `Contact Us` | Header nav link |
| `header.button1` | `Free trial` | Primary header CTA button |
| `header.button2` | `Main page` | Secondary header button |
| `footer.heading` | `Ready to get started?` | Footer section heading |
| `footer.button1` | `Try Tabular Editor 3` | Footer CTA button |
| `footer.button2` | `Buy Tabular Editor 3` | Footer CTA button |
| `footer.aboutUs` | `About us` | Footer left link |
| `footer.contactUs` | `Contact us` | Footer left link |
| `footer.technicalSupport` | `Technical Support` | Footer left link |
| `footer.privacyPolicy` | `Privacy & Cookie policy` | Footer bottom link |
| `footer.termsConditions` | `Terms & Conditions` | Footer bottom link |
| `footer.licenseTerms` | `License terms` | Footer bottom link |
| `appliesTo` | `Applies to: ` | "Applies to" label on article metadata |
| `availableSince` | `Available since` | Version availability label (e.g., "Available since 3.5.0") |
| `availableIn` | `Available in` | Version range label (e.g., "Available in 3.5.0–3.8.0") |
| `inThisArticle` | `In this article` | Sidebar table of contents heading |
| `searchResultsCount` | `{count} results for "{query}"` | Search results summary |
| `searchNoResults` | `No results for "{query}"` | No search results message |
| `tocFilter` | `Filter by title` | TOC filter input placeholder |
| `nextArticle` | `Next` | Next article navigation |
| `prevArticle` | `Previous` | Previous article navigation |
| `themeLight` | `Light` | Theme picker option |
| `themeDark` | `Dark` | Theme picker option |
| `themeAuto` | `Auto` | Theme picker option |
| `changeTheme` | `Change theme` | Theme picker label |
| `copy` | `Copy` | Code block copy button |
| `downloadPdf` | `Download PDF` | PDF download button |
| `search` | `Search documentation` | Search input placeholder |
| `note` | `Note` | Alert box heading |
| `warning` | `Warning` | Alert box heading |
| `tip` | `Tip` | Alert box heading |
| `important` | `Important` | Alert box heading |
| `caution` | `Caution` | Alert box heading |
| `tableOfContents` | `Table of Contents` | Mobile TOC offcanvas title |
| `selectLanguage` | `Select language` | Language picker label |
| `copyCode` | `Copy code` | Code block copy button aria-label |
