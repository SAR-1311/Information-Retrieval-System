# 🔎 Information Retrieval System

**A search engine in Python for 5,000 news articles. It finds documents with Boolean, phrase and proximity queries, and ranks them with TF-IDF and cosine similarity.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-Porter%20stemmer-3776AB?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-TREC%205000%20news-555555?style=flat-square)

Coursework for **Text Technology for Data Science**. It's a small version of the machinery inside a real search engine: clean the text, build an index, answer queries, rank the results.

---

## What it does

You give it a query and it returns matching articles from the **TREC 5000** collection (5,000 English news articles). It supports four ways of searching:

| Mode | What it finds | Example query |
|---|---|---|
| **Boolean** | Articles that match terms combined with logical operators | {{TODO: an example from queries.boolean.txt}} |
| **Phrase** | Articles where the words appear next to each other, in that exact order | {{TODO: an example phrase query}} |
| **Proximity** | Articles where two words appear within a set distance of each other | {{TODO: an example, in your query syntax}} |
| **Ranked (TF-IDF)** | Every article scored against the query, best match first | {{TODO: an example from queries.ranked.txt}} |

## How it works

```mermaid
flowchart LR
  A["TREC 5000 XML<br/>5,000 articles"] --> B["Tokenise"]
  B --> C["Remove stopwords"]
  C --> D["Stem<br/>(Porter)"]
  D --> E["Positional<br/>inverted index"]
  Q["Query"] --> P["Same preprocessing"]
  P --> S["Boolean / Phrase /<br/>Proximity / TF-IDF"]
  E --> S
  S --> R["Results files"]
```

**1. Preprocessing.** Every article (headline and body) and every query goes through the same three steps:

- **Tokenise:** a regular expression splits the text into alphanumeric words, ignores punctuation and special characters, and lowercases everything.
- **Remove stopwords:** common words like "the", "is" and "at" are dropped, using the supplied `Stopwords.txt`. They appear in almost every document, so indexing them makes the index bigger without making search better.
- **Stem:** NLTK's Porter stemmer reduces words to their root, so different forms of a word match each other.

**2. The positional inverted index.** For every term, the index stores which documents it appears in **and at which positions** in each document, in a nested dictionary. Positions are what make phrase and proximity search possible. Here is the idea in miniature:

```python
{
  "market": {            # a stemmed term
    12: [3, 41],         # appears in document 12, at word positions 3 and 41
    87: [15],            # and in document 87, at position 15
  },
  # ...
}
```

**3. Searching.** All four modes work off that one index:

- **Boolean:** looks up each query term and combines the results with the logical operators.
- **Phrase:** checks the stored positions to see whether the words occur next to each other, in order.
- **Proximity:** computes the distance between the positions of two words and keeps documents where it is within the limit.
- **Ranked:** weights terms with TF-IDF and scores each document against the query by cosine similarity. {{TODO: which TF-IDF variant you used, e.g. "(1 + log10 tf) × log10(N / df)"}}

## What happens without stopword removal?

I reran the whole system with stopword removal turned off (`use_stopword = False`) to see what it changes:

| | Stopwords removed (default) | Stopwords kept |
|---|---|---|
| Index size | Smaller | Larger |
| Indexing and query speed | Faster | Slightly slower |
| Documents matched per query | Fewer | More (higher recall) |
| Result quality | Cleaner (higher precision) | Noisier, with more irrelevant results |
| Vocabulary size | {{TODO: number}} | {{TODO: number}} |
| Index build time | {{TODO: seconds}} | {{TODO: seconds}} |

The first four rows come from comparing the two runs. {{TODO: if you scored the two runs against relevance judgements, replace that with the numbers. If you didn't, keep this sentence and fill in the last two rows, which take two minutes to measure}}

## What I learned

- **Queries must be preprocessed exactly like the documents.** If the index is stemmed and the query isn't, nothing matches.
- **Stopword removal buys precision and speed. Stemming buys recall.** I tested the first by turning stopword removal off and comparing the two runs.
- **Phrase and proximity search need positions.** A plain term-to-document index can't answer them, which is why the index stores positions.

The hard parts:

- **Parsing the XML.** The fields weren't consistent across articles.
- **Getting position matching right** for phrase and proximity queries.
- **Memory.** Storing every position makes the index large.
- **Getting the maths right** for TF-IDF and cosine similarity. The normalisation needs care.

## Limitations

- **No scored evaluation yet.** There is no precision@k or nDCG against relevance judgements, so the quality claims above are observations, not measurements. {{TODO: if you did score the results, replace this bullet with the numbers}}
- **The whole index lives in memory** as nested dictionaries, and I haven't compressed it.
- **Porter stemming is blunt.** It sometimes joins words that aren't related and misses ones that are.
- **Built and tested on 5,000 articles.** It's a coursework-sized collection, not a web-scale one.

## What I'd do next

- **Measure quality properly:** hand-judge relevance for 10 to 20 queries and report precision@10 and nDCG.
- **Try lemmatisation** instead of stemming.
- **Compress the index** to cut memory use.
- **Compare against BM25**, which is the usual stronger baseline than TF-IDF.

**Inputs:**

- the TREC 5000 XML file: {{TODO: filename, and where people can get it}}
- `Stopwords.txt`

**Outputs:** 
- `queries.boolean.txt` and `queries.ranked.txt`

Set `use_stopword = False` in the notebook to run the no-stopword version.

