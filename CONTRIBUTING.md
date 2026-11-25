# Contributing

Thanks for looking. This is a curated list of open source takeoff and estimating projects. Add one by sending a
pull request that adds a single row to `sources/tools.csv`, or by opening the
[new entry form](../../issues/new?template=suggest_tool.md). Licence, language and last commit are read from the
GitHub API, so you only supply the entry and an honest caveat.

## What gets in

- **Open source or source-available code, data or models** that help with takeoff, estimating, bills of
  quantities, or AI working on them.
- **A real repository.** It must contain the thing it describes, not only a link to a download or a product page.
- **A caveat you would say to a colleague.** What is it *not* good for? What catches people out: age, licence,
  scope, language, what runs locally?
- **Say if you work on it.** Entries by their authors are welcome and are labelled.

## What does not

- Repositories that exist to sell or redirect downloads of commercial software.
- Projects with no code and no data.
- Claims of accuracy with no way to check them. If a project publishes numbers, say they are the author's own.

## Rows

`name,kind,url,category,what_it_does,caveat`. Use `github` for a repository and `link` for a standard or public
dataset. Do not edit the generated table in `README.md`: run `python3 scripts/refresh.py` (set `GITHUB_TOKEN` to
avoid rate limits), then `python3 scripts/validate.py`, and commit the results.

## House rules

- **Honest over impressive.** Say what is untested or approximate.
- **No confidential material.** No real project, client or price data in examples.
- **Licence.** By contributing you agree your work is released under this repository's licence (see `LICENSE`).

See also the [code of conduct](CODE_OF_CONDUCT.md).
