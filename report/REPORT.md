# Information Retrieval Assignment Report

## Application and dataset

The Streamlit app loads 55 unique Sherlock Holmes stories from the manifest and
supports TXT, DOCX, and PDF. `app.py` is standalone: it holds the document,
preprocessing, indexing, retrieval, benchmark, and tolerant-search code, ordered
by assignment task (A to E), followed by the Streamlit tabs in the same order.
The experiments for Tasks B–E run live in the app. Both use the fixed queries, relevance judgments, and spelling
cases in `dataset/experiment_config.json`.

The corpus contains 19 TXT, 18 DOCX, and 18 PDF documents. Extraction removes
the initial `Document ID`, `Collection`, `Source`, and separator header lines
before indexing. Numeric story content is retained: e.g. `30,000` and `2,000`
remain single tokens, while the metadata eBook IDs no longer enter the index.
The standalone token `000` is absent after this change; remaining numeric terms
occur in story dates, prices, measurements, and numbered lists. Numeric terms
are excluded from the representative dictionary timing query sample.

## Retrieval evaluation

Twelve fixed queries cover inflected forms such as *running*, *children*,
*bought*, *written*, *feet*, *mice*, and *stolen*, as well as function-word
queries. Each query lists its accepted surface forms (inflections and irregular
variants, e.g. *buy/buys/buying/bought*) in `dataset/experiment_config.json`. A
document is relevant if its raw text contains any listed form as a whole word
or phrase. Judgments are therefore complete for the corpus and independent of
the indexes and normalizers being compared. The same OR retrieval mode, query
set, and judgments are used throughout. Precision@5 divides by five, Recall is
measured over all retrieved documents, and MAP is averaged across the 12 queries.

| Normalization | Precision@5 | Recall | MAP |
|---|---:|---:|---:|
| None | 0.833 | 0.657 | 0.624 |
| Porter stemming | 0.833 | 0.689 | 0.657 |
| POS-aware WordNet lemmatization | 0.850 | 0.805 | 0.772 |

POS-aware lemmatization had the highest MAP and recall. It maps irregular forms
(*bought*, *better*, *feet*, *mice*, *stolen*) to their lemma, which Porter
stemming cannot do; stemming still beat the baseline on regular inflections.
POS tagging maps Penn Treebank tags to WordNet noun, verb, adjective, or adverb
categories, with noun as the fallback. Lemmatization is therefore the better
choice for this dataset. The result is specific to the corpus, the surface-form
judgments, and the OR ranking.

| Stop-word removal | Precision@5 | Recall | MAP |
|---|---:|---:|---:|
| Disabled | 0.917 | 0.740 | 0.708 |
| Enabled | 0.833 | 0.657 | 0.624 |

Removal lowered MAP by 0.083 and Precision@5 by 0.083 on this fixed set.
Removing common words can reduce noisy matches, but the query `to be` becomes
empty when stop-word removal is enabled. This demonstrates that stop-word
removal can harm function-word-sensitive searches.

## Spelling correction

The typo benchmark contains 12 single-character substitutions, insertions,
deletions, and transpositions. The k-gram filter requires at least 40% trigram
overlap and a plausible length; for very short queries with too few candidates,
it falls back to terms one character longer or shorter. Both methods return the
same top-eight expected-term recall on this test:

| Method | Expected term in top 8 | Mean candidates checked per typo |
|---|---:|---:|
| K-gram filter + Levenshtein | 12/12 | 18.4 |
| Vocabulary-wide Levenshtein | 12/12 | 16,123 |

The k-gram method checked about 99.89% fewer candidates on average for this
test set. This is a limited benchmark, not a guarantee of perfect recall for
arbitrary misspellings. The fixed `crtainly` example suggests `certainly` at
edit distance 1 and retrieves its postings.

## BST and B-tree timing

Both structures use the same 32 present and 32 absent alphabetic queries.
Queries are at least three characters long; numeric terms and extraction
artifacts are not used in this benchmark. The BST insertion sequence is the
sorted vocabulary shuffled with `random.Random(36)`. B-tree order 8 means a
maximum of eight children (seven keys) per node. Each result is the median of
seven timed runs, each with 100 repetitions after three warmups; ranges show
the observed minimum and maximum in microseconds per query.

| Structure | Set | Lookup median (range) | Present retrieval median (range) |
|---|---|---:|---:|
| BST | Present | 0.570 (0.544–0.587) | 0.749 (0.728–0.800) |
| B-tree, order 8 | Present | 0.966 (0.949–1.067) | 1.232 (1.169–1.303) |
| BST | Absent | 0.342 (0.337–0.378) | N/A |
| B-tree, order 8 | Absent | 0.722 (0.701–0.828) | N/A |

The BST was faster in these measured runs, and the present-query lookup and
retrieval ranges did not overlap. The result remains machine- and
implementation-specific; it is not a general performance claim. The Streamlit
app reruns this benchmark live, so its precise microsecond values can differ
from the values reported here even though the query selection and procedure match.

## Phrase retrieval and tolerant-search observations

For the corpus-derived phrase `a scandal in`, the biword index returned
`SH001`, `SH010`, and `SH033`; positional matching returned `SH001` and
`SH010`. The biword-only `SH033` result demonstrates that pair membership does
not prove the whole phrase is consecutive and ordered.

The Tolerant retrieval tab also demonstrates wildcard matching and Soundex. In
the recorded run, the `beck` Soundex query returned eight suggestions and included `back`,
but also returned unrelated sound-alike terms. Phonetic similarity is therefore
a candidate-generation aid, not a semantic relevance test.

## Virtual Lab explanation and evidence

In the Streamlit workflow, select the repository dataset in the sidebar. The
Task B tab shows tokenization, lowercasing, stop-word removal, normalization,
and the fixed-query evaluation. The inverted-index tab exposes postings; the
phrase tab compares biword and positional results; the dictionary tab reports
tree setup and repeated timings; and the tolerant-retrieval tab shows the typo
benchmark, wildcard search, and spelling suggestions. These are the same
sections to demonstrate in the BITS Virtual Lab.

The screenshots below are local-browser captures of the app, not BITS Virtual
Lab evidence. I could not access the BITS portal in this environment, so genuine
portal screenshots or a recording still need to be captured there if required
by the instructor.

| Screenshot | Section |
|---|---|
| `screenshots/local-home.png` | Local app and document collection |
| `screenshots/local-preprocessing.png` | Task B preprocessing and evaluation |
| `screenshots/local-phrase.png` | Task C phrase retrieval |
| `screenshots/local-dictionary.png` | Task D tree benchmark |
| `screenshots/local-tolerant.png` | Task E spelling and wildcard retrieval |

## Inference and Discussion

1. **Which preprocessing technique improved retrieval quality?** Both
   normalizers improved on no normalization (MAP 0.624): Porter stemming reached
   0.657 and POS-aware lemmatization 0.772, with recall rising from 0.657 to
   0.689 and 0.805. Keeping stop words scored higher than removing them (MAP
   0.708 vs 0.624), because function-word queries such as `to be` become empty.
2. **Stemming or lemmatization?** Lemmatization. It handles the irregular
   verbs and plurals common in the stories, which suffix stripping cannot,
   at the cost of the WordNet and tagger dependency and slower processing.
3. **Which phrase index was more accurate?** The positional index: it checks
   order and adjacency. For `a scandal in`, the biword index returned an extra
   false positive (`SH033`) that positional matching excluded.
4. **Which tree was faster?** The BST, in the measured runs (see the BST and
   B-tree table). Ranges did not overlap, but the result is specific to this
   vocabulary, insertion order, B-tree order, and machine.
5. **How tolerant was the retrieval model?** The expected term was in the
   top eight for 12/12 typos with both k-gram filtering and full-vocabulary
   Levenshtein, with k-gram checking about 99.9% fewer candidates. Wildcards
   and Soundex add coverage, but Soundex returns unrelated sound-alikes.
6. **Limitations.** 55 documents and 12 queries; relevance is defined by
   hand-listed surface forms, which rewards variant matching and ignores
   topical relevance; unranked OR/AND retrieval with simple term-count scoring;
   in-memory trees with one benchmark configuration; no spreadsheet support;
   single-machine timings.
7. **Improvements.** Use TF-IDF or BM25 ranking, build larger and topical
   relevance judgments, add fuzzy phrase matching, test several B-tree orders
   and larger vocabularies with disk-based structures, and combine
   edit-distance with phonetic ranking for tolerant search.

## Limitations and submission note

The evaluation uses 12 manually judged queries over a 55-document collection;
judgment choices and ranking behavior limit generalization. Timing results
cover one vocabulary, one seeded insertion order, one B-tree order, and one
machine. The collection currently contains TXT, DOCX, and PDF only and does
not include or read XLSX files.

## Reproducibility

From the repository root, install `requirements.txt`, then run:

```bash
streamlit run app.py
```

The NLTK data needed for POS-aware lemmatization is bundled in `nltk_data/`, so
no download is required. If the folder is missing, the app tries to download the
data, or you can run
`python -m nltk.downloader wordnet omw-1.4 averaged_perceptron_tagger_eng`.

The experiment inputs and surface-form relevance judgments are versioned in
`dataset/experiment_config.json`.
