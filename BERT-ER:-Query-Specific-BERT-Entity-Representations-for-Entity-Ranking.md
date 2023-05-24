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
| [Indexes](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/wiki/Entity-Retrieval-Using-Fine-Grained-Entity-Aspects#121-pre-built-lucene-indexes) |  Pre-built Lucene indexes for Wikipedia used in this work.|

:exclamation: **Data leakage for TREC CAR**

In the construction of the CAR `AllButBenchmark` dataset, the organizers utilized several metadata fields, one of which was `inlinks` (links from other Wikipedia pages to the current page). The ground truth for each query was created by incorporating all entity links from the corresponding article. Consequently, all true entities possess an `inlink` from the query entity.

However, the `page` index we used only contained full text and lacked meta fields. This led to a conundrum when calculating the entity expansion (such as ECM, ECM-RM, ECM-Psg), where we relied on inlinks from the entity index. One of the complications arose from the fact that we couldn't exclude all query entities from inlinks because any page could potentially serve as a query. For instance, a page titled "Large Train" could be a valid query.

To overcome these challenges, we implemented a solution referred to as "killed" runs. The essence of this solution lies in the careful construction of an expansion distribution over entities, where we always filter out the query entity - in other words, any entity that has the same ID as the query entity. This methodology involves developing versions of the entity link expansion similar to RM3 (where you divide by the total number of entity mentions).

In addition, we experimented with an NER `PageViaSection` approach. This method deploys section path queries for each section, following which, it aggregates all rankings via either Reciprocal Rank (RecipRank) or Rank Score Normalization, as used in RM3. In the latter case, the scores are represented as a renormalized multinomial distribution.

:exclamation: **New results/data for BERT-ER on TREC CAR**

Following the identification of the data leakage described above, we re-ran our code using new runs on TREC CAR. You can find the new runs, data, models, etc. for the CAR dataset below.

| Resource | Comments |
|:--------|:-------------|
| [CAR](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/ETpgkFKoeEBNtdOv6SOC1ZIBCXsn15dZ7KigjT0rmP-bbQ?e=sxLvvz) | New data, runs, and trained models for TREC CAR dataset.|

## 2. How do I create the Wikipedia indexes used in this work myself?

The code to create the various indexes used in this work can be found [here](https://github.com/laura-dietz/trec-car-methods). See the README of the repository for how to use the code. 

## 3. Necessary Installations

**Coding.** The code is partially in Java and partially in Python. Hence, you would need both Java and Python installed on your system. The code has been tested using **Java openJDK 13** and **Python 3.7**. 

**Libraries.** To run the code, the following libraries need to be installed:
1. **TREC CAR Tools.** The TREC CAR data can be read using the official `trec-car-tools`. The Python code for creating [QueryId &rarr; Query](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/blob/master/python/create_query_id_to_name_mapping.py) and [EntityId &rarr; EntityName](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/blob/master/python/create_entity_id_to_name_mapping.py) mappings requires `trec-car-tools` to read the TREC CAR data. It can be installed via pip as follows: `pip install trec-car-tools`. For more information, [read the documentation](https://trec-car-tools.readthedocs.io/en/latest/), and [see the Github repository](https://github.com/TREMA-UNH/trec-car-tools).
2. **TagMe Entity Linker.** We use the TagMe entity linker to [entity link the queries](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/blob/master/python/create_query_annotations.py). It can be installed via pip as follows: `pip install tagme`. For more details, [read the documentation](https://pypi.org/project/tagme/), [see the demo](https://tagme.d4science.org/tagme/), and [read the paper](https://dl.acm.org/doi/pdf/10.1145/1871437.1871689?casa_token=dUr_eu7goxQAAAAA%3A5dwXjRtjVbwFHfVfaGc3o56VqiqHbdNGQGHthth1KoQYUxmH1uF_VPUaw2H_IFfoZX-FdlkqgKk).

**Install Java Code.** To install the Java code, you need Maven. We tested the code using Maven v3.6.3. 
- Clone this repository using `git clone`. 
- Inside the repository, there are two folders: java (containing the java code) and python (containing the python code). From the java directory, run the following command: `mvn clean install`. This should create a jar file called `SIGIR2022-BERT-ER-1.0-SNAPSHOT-jar-with-dependencies.jar` inside `java/target`.

The Python scripts have a help function which may be called using the `--help` option with the script. For example, `python create_train_data.py --help`.
