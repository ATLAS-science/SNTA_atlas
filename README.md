# SNTA Authors Atlas

**Open the atlas: https://atlas-science.github.io/SNTA_atlas/**

A map of the people of **SNTA, the International Workshop on Systems and Network Telemetry and Analytics (Scalable Network Traffic Analytics in 2018)**: a workshop on measuring computer systems and networks and learning from these measurements.

- Every circle is a person who wrote a paper or gave a talk at SNTA.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's SNTA papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

SNTA has its own organizers and programme committee, but it always met together with a bigger
conference (its *host*). It began in 2018 with ICDCS in Vienna as the International Workshop on Scalable Network Traffic Analytics; from 2019 to 2024 it met with HPDC as the Workshop on Systems and Network Telemetry and Analytics, keeping its count.

| Host | Conference | Years |
|---|---|---|
| ICDCS | The IEEE International Conference on Distributed Computing Systems | 2018 |
| HPDC | The ACM International Symposium on High-Performance Parallel and Distributed Computing | 2019-2024 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the SNTA galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the current
build are in [`data/stats.json`](data/stats.json).

- **Papers** and **talks** come from the programme pages of the workshop's web site (https://sntaworkshop.github.io/snta/SNTA-archive.html), every year.
  When dblp lists a paper (in the book of the host conference), its authors are taken from dblp, which gives
  every author an id of their own; otherwise they are written as the programme prints them.
- **Talks**: keynotes, invited and expert talks, work-in-progress talks and panels are shown with a label and
  counted apart from the papers.
- **Not complete yet**: the session chairs of 2018, 2020 and 2024.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
