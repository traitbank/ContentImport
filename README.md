# ContentImport

The issue tracker for **content and data import work at the [Encyclopedia of Life (EOL)](https://eol.org)** and now for the **TraitBank project**.

This repository holds no code. All the work is in its **[Issues](https://github.com/traitbank/ContentImport/issues)**. Each issue is one dataset, connector or data task, and is where its discussion, decisions and status updates are kept.

The repository started in 2018 as a fallback for when Jira was down ([#4](https://github.com/traitbank/ContentImport/issues/4)), and has been the main place for these tickets since.

## What goes here

Open an issue for:

- **A new dataset or resource to import**: a partner's dataset, a paper's supplementary data, or a website to harvest.
- **A change to an existing connector or resource**: wrong values, missing records, a new source version, a failed run.
- **Trait data (TraitBank)**: terms, references, units, associations, and the trait files published on Zenodo.
- **Data processing**: name matching, text mining, maps and media.
- **Infrastructure for the connectors**: running them, deployment, the Neo4j graph database.

Before you open a new issue, search the [open and closed issues](https://github.com/traitbank/ContentImport/issues?q=is%3Aissue); there may already be one for the same dataset. If so, comment there.

## Main topics

| Topic                                                                                                               | Issues                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **TraitBank 1.0**: new trait files (`taxon.tsv`, `traits.tsv`) on Zenodo, and the graph data model                  | [#32](https://github.com/traitbank/ContentImport/issues/32), [#35](https://github.com/traitbank/ContentImport/issues/35), [#55](https://github.com/traitbank/ContentImport/issues/55)                                                                                                               |
| **TraitBank maintenance**: terms and references                                                                     | [#53](https://github.com/traitbank/ContentImport/issues/53), [#52](https://github.com/traitbank/ContentImport/issues/52)                                                                                                                                                                      |
| **Moving resources to Zenodo**: connector resources, Data Managers' datasets, OpenData                              | [#54](https://github.com/traitbank/ContentImport/issues/54), [#59](https://github.com/traitbank/ContentImport/issues/59), [#16](https://github.com/traitbank/ContentImport/issues/16), [#18](https://github.com/traitbank/ContentImport/issues/18)                                                        |
| **Individual resources**: FishBase, AmphibiaWeb, MAD traits, Botany Literature, TreatmentBank, TRY, GloBI, WoRMS, … | e.g. [#57](https://github.com/traitbank/ContentImport/issues/57), [#58](https://github.com/traitbank/ContentImport/issues/58), [#60](https://github.com/traitbank/ContentImport/issues/60), [#56](https://github.com/traitbank/ContentImport/issues/56)                                                   |
| **Name matching**                                                                                                   | [#51](https://github.com/traitbank/ContentImport/issues/51), [#33](https://github.com/traitbank/ContentImport/issues/33)                                                                                                                                                                      |
| **Text mining**                                                                                                     | [#26](https://github.com/traitbank/ContentImport/issues/26), [#36](https://github.com/traitbank/ContentImport/issues/36), [#39](https://github.com/traitbank/ContentImport/issues/39), [#40](https://github.com/traitbank/ContentImport/issues/40), [#41](https://github.com/traitbank/ContentImport/issues/41) |
| **Connector status**: failed or pending runs                                                                        | [#19](https://github.com/traitbank/ContentImport/issues/19), [#15](https://github.com/traitbank/ContentImport/issues/15)                                                                                                                                                                      |
| **Infrastructure**: codebase, Kubernetes, ways to run the connectors                                                | [#22](https://github.com/traitbank/ContentImport/issues/22), [#46](https://github.com/traitbank/ContentImport/issues/46), [#47](https://github.com/traitbank/ContentImport/issues/47), [#49](https://github.com/traitbank/ContentImport/issues/49)                                                        |

## Writing a good issue

- **Title**: the name of the dataset or task, e.g. "FishBase" or "TraitBank Terms Maintenance".
- **Source**: a link to the dataset, paper, Zenodo record or website.
- **What is needed**: import, update, fix or investigate, and why.
- **Examples**: a few rows, taxa or IDs that show the problem. For a big file, attach it zipped.
- **Mention** the people who need to see it.

One issue per dataset or task keeps its history in one place. Close the issue when the work is done, with a short note on what was done.

## Related

- [EOL on Zenodo](https://zenodo.org/communities/eol): where TraitBank data and other EOL resources are published.
- [EOL/unmappable_reference_identifiers](https://github.com/EOL/unmappable_reference_identifiers): reference IDs that need a full citation added by hand.
- [eol.org](https://eol.org)
