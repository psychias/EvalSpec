# What changed from the previous site

The previous site was one page: the interactive article, with links to the code and the
dataset. This site is built around the standard. The article is one of its eight pages.

| | Previous site | This site |
|---|---|---|
| Purpose | Present the paper | Host EvalSpec as a reporting standard: specify it, look records up, take submissions, show what has been submitted. The paper is the evidence for it |
| Home page | The article | What EvalSpec is, a lookup by Hugging Face id, three findings of the paper, the ways to report a result, the citation |
| EvalSpec | A section and a figure in the article | A specification page: version, field tables with types and rules, scoring modes, provenance tags, conformance, the mapping onto Every Eval Ever, JSON Schema, worked examples, open questions |
| Relation to EEE | Mentioned in the article | Stated on the home page and the Spec page: EvalSpec is a conformance profile that extends the EEE schema, and every record is an EEE file |
| Records | Not shown; a link to the dataset | A registry: every record with its fields and who filled each one in, and a page for each model |
| Lookup | None | By Hugging Face id, with suggestions while typing. `organisation/name` and `name` find the same model |
| Leaderboard | None | A transparency board. Sources are ranked by how much of their procedure they report first-hand. Scores are never ranked |
| Author-reported and predicted | Not distinguished | Two tracks, derived from the provenance tag of each record and shown separately on every page |
| Submission | None | Form, check in the browser, conversion into a datastore file, pull-request instructions; a route for runs (the hook), for corrections of predicted records, and for records read by a language model |
| Validator | None | `tools/evalspec.py` on the command line and `assets/js/evalspec.js` in the browser, with the same rules, tested against each other |
| Statistics | Fixed figures inside the article | A page with counts recomputed from the datastore at every build, next to the paper's figures, which stay frozen |
| Releases | Three links in the top bar | A Data page that lists every release, with licences and the commands to rebuild the site |
| Name of the datastore | Linked as `EEE_datastore` | Called "EvalSpec". The Hugging Face address is one setting in `config.json` |
| Build | `source/build.py` wrote one page | `source/build.py` writes all pages from `config.json`, `spec/fields.json`, the templates and a folder of EEE files |
| Appearance | The article template | The article as it was. The new pages use a plainer style of their own: Atkinson Hyperlegible, a blue top bar, and one visual rule for provenance (solid: first-hand, grey: read by a language model, hatched: inferred, dashed outline: not on record) |

## What did not change

- The article's text, figures, footnotes and references. Three short sentences were added
  that point to the Spec, Registry and Data pages; nothing else was reworded. (The article
  was later shortened to an overview of the paper; see the last section.)
- The article's script and styles, apart from the top bar and footer, which are now the
  site's own, and the typeface.
- The six tables behind the article's figures.

## What moved

- The article is at `article.html`. The address of the site now shows the new home page.
  A link to a section of the article written for the old address, such as `…/#audit`,
  is passed on to `article.html#audit`.
- The six tables are in `data/paper/` (they were in `data/`). `data/` now holds what the
  build writes.
- `source/article.src.html` is `source/pages/article.src.html`, and holds the body of the
  article only; the frame of the page comes from the build.
- The dates and links that were marked `EDIT` in the old page are settings in `config.json`.

## Synchronized with the final paper (November 2026)

The site was brought in line with the camera-ready version of the paper. The methodology,
the validator rules, the registry data and the build were not changed; the registry pages
keep the records of the build of 20 November 2026.

- **Title and authors.** The title is "LLM Evaluation Discrepancies and How to Prevent Them"
  everywhere (pages, citation, BibTeX, `fields.json`, the article's preview image).
  Affiliations follow the paper: Hanna Hubarava, University of Bern, Department of Clinical
  Research; Pius von Däniken, University of Zurich and Zurich University of Applied Sciences.
- **Wording.** EvalSpec is called a minimum reporting *specification*, as in the paper,
  instead of a standard (tagline, home page, preview image).
- **Article.** Shortened from the long interactive article to an overview of the paper: the
  opening example (Figure 1), four findings, EvalSpec and the limitations. It keeps the
  coverage and overlap figures, which the Statistics page also shows; the other figures are
  in the paper. Captions follow the paper, and the references are those the overview cites.
- **Paper references.** Appendices are numbered as in the paper (A1 to A14): the field set
  is in Appendix A11, no longer "Appendix J". Experiments are called Exp1, Exp2 and Exp3.
- **Field descriptions.** The descriptions in `spec/fields.json` and
  `data/paper/evalspec_fields.json` are those of Table 2 (for example `scoring_mode`: "One
  of log-likelihood, generation, preference, or execution").
- **Hook example.** `spec/examples/hook-output.json` is the record printed in the paper
  (Figure 9): the factorial-grid run of 19 April 2026, with the prompt hash of the GSM8K
  template, `sha256:4c78…`, written in full. The Spec page no longer says that the paper's
  example writes `eval_timestamp`.
- **Bundled sample.** Paper references updated, and three values aligned with the record
  tables of the paper: both TruthfulQA records are six-shot (Table 14); the RecurrentGemma
  BBH record states no shot count and reports `accuracy`, the leaderboard's BBH records
  `acc_norm` (Table 11).
