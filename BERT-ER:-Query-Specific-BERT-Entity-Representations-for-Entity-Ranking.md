Shubham Chatterjee and Laura Dietz. 2022. [BERT-ER: Query-specific BERT Entity Representations for
Entity Ranking](https://www.cs.unh.edu/~sc1242/publications/pdf/sigir2022.pdf). In _Proceedings of the 45th International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR ’22)._

This is an online appendix for the paper. This page contains:
- Instructions on how to execute the code. 
- Links to datasets used and additional resources developed for this paper.

Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

All data associated with this work is licensed and released under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa]. The TREC Complex Answer Retrieval and entity aspect linking datasets have their individual licenses. For details, check the respective web pages.

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg

## 1. Downloads
### 1.1. Publicly available datasets

| Resource | Comments |
|:--------|:-------------|
| [TREC Complex Answer Retrieval (CAR) dataset](http://trec-car.cs.unh.edu/datareleases/) | We use the following subsets: `BenchmarkY1-Train`, `BenchmarkY2-Test`, `unprocessedAllButBenchmark`, `paragraphCorpus`. |
| [DBpedia-Entity v2 CAR dataset](https://github.com/TREMA-UNH/DBpediaV2-entity-CAR) | Dataset [DBpedia-Entity v2](https://iai-group.github.io/DBpedia-Entity/) projected onto TREC CAR year 2 entities. |
| [Entity aspect linking dataset](https://www.cs.unh.edu/~dietz/eal-dataset-2020/) | We use the aspect catalog. |

### 1.2. Resources released with this work

| Resource | Comments |
|:--------|:-------------|
| [CAR](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/ETpgkFKoeEBNtdOv6SOC1ZIBCXsn15dZ7KigjT0rmP-bbQ?e=sxLvvz) | Data, runs, and trained models for TREC CAR dataset.|
| DBpedia-Entity v2 [[Part 1]](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EdZt6AA-aMBMmkRiCj4IlM0B63bTUIdVLbiuHPk6w9985A?e=MUwbuI) [[Part 2]](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EbqjQHgrJlhJoKfX-0_cIaYBm6ix1SX-81Wj-tZXnGCs_w?e=5gskwg)| Data, runs, and trained models for DBpedia-Entity v2 dataset.|
| [Embeddings](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/ETRbJhxRPeJCtOBoiyl_6CcB2IXsMdw5MuwzBLSU5sKmoQ?e=8AGz7L) |  Mapping from CAR EntityIds to Wikipedia2Vec/E-BERT/ERNIE embeddings.|
| [Query-specific entity embeddings](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EUBoNIM0dBlLr3bKQ5PthZ4BKkiNKbKHgxkpU572SGuYJQ?e=zdYwjn) | Query-specific embeddings produced as part of this work.|

