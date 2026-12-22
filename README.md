# ChipletNet Authors Atlas

**Open the atlas: https://atlas-science.github.io/ChipletNet_atlas/**

A map of the people of **ChipletNet**, a workshop on chiplets: small chips that are put together like bricks to make
a big one.

The first ChipletNet, "Chiplets Are Here - How Do We Adapt?", is planned for June 10-11, 2027 in Atlanta. It is a
workshop paid for by the US National Science Foundation (NSF), and people come by invitation. **It has not taken place
yet**, so for now the map shows only its three organizers. The programme and the speakers will be added when the
workshop publishes them.

- Every circle is a person who takes part in ChipletNet.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at ChipletNet.

## Where it meets

| Host | Conference | Years in this atlas |
|---|---|---|
| FCRC | Federated Computing Research Conference, a week shared by several ACM conferences | 2027 |

The page of the workshop names FCRC as a whole, not one of its conferences.

## Where the data come from

- The dates, the place and the organizers come from [the page of the workshop](https://chiplet-networks.github.io/nsfworkshop2027/).
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own.
- **Not complete yet**: the programme and the speakers of 2027.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
