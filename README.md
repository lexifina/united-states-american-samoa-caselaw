# United States, the High Court of American Samoa and other courts of American Samoa: case law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Decisions of the High Court of American Samoa and other courts of American Samoa (United States) in this repository: how many are held, by the year they were given, and how complete and correct the record is" src="data/effort-light.svg" width="880">
</picture>

The decisions of the High Court of American Samoa and other courts of American Samoa (United States) as a git history: one file and one commit per decision, in date order, dated by the day it was given and credited to the court that gave it.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the case law of United States, the High Court of American Samoa and other courts of American Samoa, which global-law reads at `united-states/american-samoa/caselaw/`.

**What is in it now:** 2,167 decisions of 2 courts or court divisions, from 27 September 1900 to 27 December 2005.

| Folder | Court | Decisions |
| --- | --- | ---: |
| [`decisions/high-court-of-american-samoa`](decisions/high-court-of-american-samoa) | High Court of American Samoa | 2,162 |
| [`decisions/american-samoa-district-court`](decisions/american-samoa-district-court) | American Samoa District Court | 5 |

Each file has front matter with the court, the date, the number and the source, then the decision: `decisions/high-court-of-american-samoa/1990/16-Am-Samoa-2d-117.md` is one of them.

The text is in English. No translation is made.

## About this collection

_This section was written when the collection was first built, and is kept as it was. Where a count or a last day in it differs from the table above, the table is right: it is counted from the repository as it stands._

Every published opinion of the High Court of American Samoa and 1 other court of American Samoa in the Caselaw Access Project, as a git history: one file per decision, one commit
per decision, dated the day it was decided. 2,160 decisions from 1900-09-27 to the end of the source (Am. Samoa 2d, Am. Samoa, Am. Samoa 3d).

### Commands made for this repository

| Question | Command |
|---|---|
| A decision by its citation | `grep -P '^<citation>\t' decision-index.tsv` then `cat <path>` |
| Decisions given in a window | `git log --format='%(trailers:key=In-force,valueonly,separator=) %an' \| awk '$1 >= "1973-01-01" && $1 <= "1973-01-31"'`: read the `In-force:` trailer, not the commit date (see Corrections), or use the global-law tools |
| Decisions citing 11 U.S.C. § 1182 | `cat judgments/united-states/federal/usc/title-11/1182.jsonl` |
| The section as the court applied it | each overlay row's `law_commit` is the section's own version in the US Code record on the day decided (or `law_record_from` when the decision is older than the record) |
| Who wrote a line? | `git blame decisions/...`: each line is credited to the decision (court and citation) |

### Dates and authors
The commit date is the day the decision was given, at noon US Eastern (`In-force:` and `Decided:`). Git cannot hold dates
before 1970, so earlier decisions are committed on 1970-01-01, a second apart, and `In-force:` holds the real day. The
author is the court and the official citation, at an address that cannot exist. These are court rulings, not laws: every
commit is `Kind: court`.

### Source
The Caselaw Access Project's bulk data (Harvard Law School Library), dedicated to the public domain under CC0; court
opinions are not copyrightable (17 U.S.C. § 105; Georgia v. Public.Resource.Org, 2020). Each file keeps its source URL.
Text is CAP's OCR, unchanged. The head matter CAP holds (syllabus, headnotes, counsel lists, the
reporter's summary) is left out: in these reporters it is written by the publisher, not the court. Each file's front matter
gives the reporter and `precedential_status: published` (every decision here was printed in a reporter; CAP records no
other status).

### What it does not show
Decisions after the end of CAP's coverage (its last volumes are of 2018-2020): CAP is a closed archive, so no nightly
build script appends here. Unpublished decisions not in the reporters, the head matter, and statute citations to US Code
titles the record does not hold.

### Corrections (2026-11-09)
An independent check of the CAP case-law repos found data defects; they are fixed here by new commits on top of the
history (nothing is rewritten). Now 2,167 decisions.

- 7 decisions added, each as its own commit dated the day decided, in date order: decisions with text the first build missed (volumes whose extract was lost, decisions merged with a different decision of the same day, docket and name, decisions CAP files under no court name or under another place's jurisdiction).
- decision-index.tsv: 25 rows added (the citations and CAP ids of decisions held here under another reporter, and of the new decisions), 7 rows that gave a citation to a different decision removed.
- `decision-dates.tsv` lists the 36 decisions whose CAP date gives only the month or the year (precision `month` or `year`); they are committed on the first day of it, and In-force says that day.

Dates in the commit history: git cannot hold dates before 1970, so a decision before 1970 is committed from 1970-01-01 noon UTC-5, a second apart.
Read the `In-force:` trailer for the day decided, not the commit date.

### Parallel-reporter copies (2026-11-09)
1 files here are the same decision as another file here, and are now listed in `decision-relations.tsv` as `same-decision-as` the file kept: one decision printed in two reporters (an official and a regional reporter, such as 604 Pa. 242 and 985 A.2d 955), each a CAP case with its own CAP id (1), or two CAP records of one case under one citation (0). Both files are kept; the kept file is the one other rows already keep, else the official reporter's, else the earlier added; decision-index.tsv now gives the other file's citations, docket and CAP id to the kept file. A pair is matched by the same day decided, a citation, docket or name in common, and the same opinion text (head matter left out): similarity of at least 0.8 over the first 4,000 characters, or one text inside the other; orders shorter than 300 characters only with the same docket on both, and never where both give dockets with no number in common.

## Questions as git commands

| Question | Command |
| --- | --- |
| What did the court decide? | `git show main:decisions/high-court-of-american-samoa/1990/16-Am-Samoa-2d-117.md` |
| The decision’s day, and the court credited with it | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- decisions/high-court-of-american-samoa/1990/16-Am-Samoa-2d-117.md` |
| Every decision of 1990 | `git log --grep="^In-force: 1990" --format="%(trailers:key=In-force,valueonly,separator=) %s"` |
| Every decision that uses a phrase | `git grep -l "appellant" -- decisions/high-court-of-american-samoa/1990` |
| Everything held from one court | `git ls-files decisions/high-court-of-american-samoa` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add united-states/american-samoa/caselaw
python3 tools/law.py show 2026-12-31 united-states/american-samoa/caselaw/decisions/high-court-of-american-samoa/1990/16-Am-Samoa-2d-117.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day of the decision, and carries it in its `In-force:` trailer.

- Git cannot store a date before 1970: an earlier decision’s commit is dated 1 January 1970, with the real day in the commit’s message.

Each decision is credited to the court that gave it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- Every commit that holds a decision names where its text came from in `Source:`.
- A correction to a text is a commit of its own, so the earlier reading stays in the history.

## What it does not show

- These are court decisions, not laws. A later decision may have overturned or departed from one held here, and that is not marked.

## Sources

The sources named under “About this collection”.

## Licence

See [`LICENSE`](LICENSE). 

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
