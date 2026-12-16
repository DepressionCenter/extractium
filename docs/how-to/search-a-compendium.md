<!--
This file is part of Extractium™
docs/how-to/search-a-compendium.md
Author(s): Gabriel Mongefranco
Created: 2026-09-08
Last Modified: 2026-12-15
Summary: How to search a built compendium with the two client libraries:
loading the container in Python and in JavaScript, supplying a query
embedder, reading the results, what the search does behind the two
calls, and the keyword-only search and suggestions that need no model.
Notes: See README file for documentation and full license information.

Copyright © 2026 The Regents of the University of Michigan

Licensed under the GNU Free Documentation License v1.3 or later.
See <https://www.gnu.org/licenses/fdl-1.3.html>. See README for full license information.

-->

# Extractium™

## How to Search a Compendium

[← Back to README](../../README.md)


## Summary

A build writes two index files. `compendium.json.gz` is the light one: one entry per page, holding the page's description and keywords. `compendium-full.json.gz` is the full one: the text of every section. Each also holds its vectors and keyword statistics. This page shows you how to search either file from Python and from JavaScript, with an embedding model for search by meaning, and without one for an instant keyword search with `#tag` filters and suggestions as you type. Both clients ship with Extractium™, need no server and no database, and give the same answers for the same question. Read it if you are writing a tool, a script, or a web page over a published index.


## What you need

1. A built compendium. The [build page](../usage.md) shows how to make one.
   Pick the file that fits. Load the light file in a browser, on a phone, or anywhere memory is short: a hit names the page that answers the question, and its text is the page's description. Load the full file when you need the matching passage itself. Both are read the same way.
2. A way to turn a question into a vector, using the same embedding model the file was built with. The file names that model in its `embedding.model` field, so you never have to guess.
3. Python 3.11.5 or newer for the Python client, or Node 18 or newer, a browser, or an edge runtime for the JavaScript client.

The clients do not embed the query themselves. That keeps them small and lets the same JavaScript file run in a browser with a local model, in a script with a hosted one, or on a server with none at all.


## Search from Python

```python
from extractium.search import load_container

index = load_container("dist/compendium-full.json.gz")   # or dist/compendium.json.gz, the light file

hits = index.search("how do I request a data extract", embed_query)

for hit in hits:
    print(hit.parent["t"], hit.parent["u"], round(hit.score, 3))
    print(hit.parent["x"])
```

`embed_query` is any function that takes one string and returns a list of numbers. With the `sentence-transformers` package that Extractium™ already installs, it looks like this:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer(index.embedding["model"])

def embed_query(text):
    return model.encode([text], normalize_embeddings=True)[0]
```

The client adds the file's query prefix for you before calling your function, so pass the plain question.

### What comes back

`search` returns a list of hits, best first, each with:

| Field | What it holds |
|---|---|
| `parent` | The whole section: its heading (`t`), text (`x`), URL (`u`), categories, and the rest of the fields the [container format](../container-format.md) lists. This is what you show a reader or hand to a language model. |
| `score` | How strong the match was, multiplied by the section's `weight`. Useful for ordering and for comparing hits inside one result list. It is not a percentage, and it is rounded to six decimal places. A weight below 1.0 means the build found the section's text on three or more pages, such as an author's bio or a licence notice, or found it to be mostly links, such as a resources page, and let it lose ties with real content. |
| `cosine` | How close the matched window is to your question, as a cosine similarity between 0 and 1. This is the number the relevance floor is checked against. |
| `child_index` | Which search window matched. |
| `start`, `end` | Where that window sits inside the section text, in UTF-16 code units. |
| `window_text` | Just the matched window, when you want to highlight it. |

An empty list means nothing was relevant enough. That is a real answer. Say so rather than showing the closest miss as if it were a match. If you do want the nearest sections anyway, for a "did you mean" list, pass `no_threshold=True`.

### Refusing the wrong file

Tell the loader which embedder you will use, and it refuses a file built with another one instead of returning quietly wrong results:

```python
index = load_container("dist/compendium-full.json.gz", model="BAAI/bge-small-en-v1.5", dims=384)
```


## Search from JavaScript

The client is one file with no dependencies and no build step: `clients/js/extractium-client.js`.

```javascript
import { inflateContainer, loadContainer } from './extractium-client.js';

const response = await fetch('https://example.org/kb/compendium.json.gz');   // the light file, sized for a browser
const index = loadContainer(await inflateContainer(await response.arrayBuffer()));

const hits = await index.search('how do I request a data extract', embedQuery);

for (const hit of hits) {
    console.log(hit.parent.t, hit.parent.u, hit.score.toFixed(3));
}
```

`embedQuery` takes one string and returns an array of numbers, or a promise for one. In a browser, transformers.js can run the same model locally:

```javascript
import { pipeline } from 'https://cdn.jsdelivr.net/npm/@huggingface/transformers';

const embedder = await pipeline('feature-extraction', index.embedding.browserModel);
const embedQuery = async (text) => (await embedder(text, { pooling: 'cls', normalize: true })).data;
```

Let the library pick the precision, as above, or name `q8`, `q4`, or `fp32`. Do not run the embedder with 16-bit arithmetic on a graphics card, which is what `dtype: 'fp16'` or `'q4f16'` with `device: 'webgpu'` asks for. On at least one integrated graphics card that distorts the query vector badly enough that a 0.88 match scores 0.63, and most questions then find nothing. If you change the precision, embed one sentence both ways and check that the two vectors agree to about 0.98.

A hit carries the same fields as in Python, with JavaScript names: `parent`, `score`, `cosine`, `childIndex`, `start`, `end`, and `windowText`. When you already have a query vector, call `index.searchWithVector(query, vector)` and skip the promise.


## Search without a model

Both clients can also answer with no embedding model at all, from the keyword statistics the file already carries. That is instant, it works on every keystroke, and it is what a search box uses while the meaning search is still loading or when a machine has no model. The results are keyword matches only: a page that says the same thing in other words is not found this way.

```python
hits = index.search_keywords("sleep data #research", k=10)
suggestions = index.suggest("sle")          # ['#Sleep Research', 'Sleep Data Automation', 'sleep', ...]
```

```javascript
const hits = index.searchKeywords('sleep data #research', { k: 10 });
const suggestions = index.suggest('sle');
```

How the query is read:

- The plain words rank sections by keyword score, the same BM25 score the hybrid search uses for its keyword half. Words are matched exactly, without regard to case, and a word under three letters is ignored, as in every keyword search over these files.
- A word that starts with `#` is a filter. `#research` keeps only the sections whose tags, keywords, or categories hold that word, compared without regard to case. The word may be a whole entry or one word of a longer one, so `#sleep` matches a page tagged `Sleep Research`, and `#peer-to-peer` matches one tagged `Peer-to-Peer`. Give several `#words` and every one of them has to match.
- A query of `#words` alone lists the matching sections in the order they sit in the file, with a score of zero.
- Each section comes back once, at its best window. In the light file a section is a page, so the result is a list of pages.
- A page's title counts once, on the page's first window, so a query that names a page finds it, and the page's shortest sections do not all carry the title's words. A section heading counts on every window of its section.

A hit has the same fields as a hit from `search`. Its `score` is the keyword score times the section's weight, and `cosine` is empty, because no vector was involved. An empty list means nothing was typed, no word matched, or no section holds every `#word`.

`suggest` completes what has been typed so far from three lists the client builds once: the tags of the compendium, returned with their `#` so a person can put one straight into the box; the page titles; and the words of the keyword vocabulary. They are compared without regard to case and merged one from each list in turn, so a short prefix gives a mix rather than ten words from the vocabulary. A prefix that begins with `#` searches the tags only. It returns ten suggestions unless you ask for another number, and nothing for a blank prefix.


## What the search does

Both clients run the same six steps. You do not have to configure any of them.

1. Two searches, not one. Your question is compared with every window by vector similarity, and separately matched word for word against the keyword statistics. A vector search finds text that means the same thing in other words. A keyword search finds an exact product name or error code. Neither alone is enough.
2. Fusing the two lists. The two rankings are merged by reciprocal rank fusion, which uses each result's position in its own list and ignores the raw scores. That is what makes two scores on completely different scales comparable.
3. Deciding what counts as relevant. A result must pass two tests. Its place in the merged ranking must be well above the middle of this query's own results. And the window itself must be close enough to the question: its cosine similarity must reach the floor for this file. The second test is the one that returns nothing for a question the compendium cannot answer, because a merged ranking always has a first place, whatever was asked.
4. Keeping the answers varied. Near-identical windows are pushed down so that four results say four things rather than one thing four times.
5. Limiting any one section. Each section is returned at most once, at its best window, so a long article cannot fill the whole answer and no section comes back twice.
6. Returning whole sections. Small windows are searched, and whole sections are returned. The match is precise, and the text you get back still has enough around it to answer from.

The floor in step 3 comes from the file. The build asks 64 everyday questions that have nothing to do with your content, such as how to bake bread, and records how well the best window in your compendium matches each one. The floor sits just above those scores, so it fits this compendium: a larger one gets a higher floor, and the light container gets a lower one than the full container. `index.cosine_min` in Python and `index.cosineMin` in JavaScript tell you the value. A file built before this existed gets a fixed 0.67, which suits the embedding model, `BAAI/bge-small-en-v1.5` with its query prefix: the best window for a question a compendium answers scored 0.70 and higher in testing, and the best window for an unrelated question mostly stayed under 0.67. It is not a perfect line. A question close to the compendium's subject that it does not answer can still pass, so an assistant should read what comes back before it answers from it. To use another floor, call the selection step yourself: `diversify` takes the floor as its last argument in both clients. An application can offer that as a setting, so a reader can ask for stricter or looser matches.


## Reranking the results

A cross-encoder reads the question and a passage together and scores how well the passage answers it. That is slower than the vector search, so it runs only over a shortlist, but it is sharper. Both clients can run one: you hand `search` a function, the way you hand it the embedder, and the client does the rest.

```python
from extractium.search import cross_encoder_reranker, load_container

index = load_container("dist/compendium-full.json.gz")
rerank = cross_encoder_reranker()       # cross-encoder/ms-marco-MiniLM-L-6-v2, loaded once

hits = index.search("how do I request a data extract", embed_query, rerank=rerank)
for hit in hits:
    print(round(hit.rerank, 3), hit.parent["t"])
```

`cross_encoder_reranker` wraps the `sentence-transformers` package that Extractium™ already installs, and downloads the model on first use. Name another model with `cross_encoder_reranker("your-org/your-model")`. Any function that takes the question and a list of passages and returns one number per passage, higher meaning better, works in its place.

```javascript
const rerank = async (query, passages) => scoresFromYourModel(query, passages);   // one number per passage

const hits = await index.search('how do I request a data extract', embedQuery, { rerank });
```

The JavaScript client ships no reranker of its own, because a second model download is a decision for the page that uses it. In a browser, transformers.js can load the same model; take its raw score per pair, as described below.

What the client does with your function:

- It selects a shortlist three times as long as the number of results you asked for, through the same relevance tests and diversity pass as an ordinary search. Over a list of exactly that size a reranker could only reorder, never replace, so the shortlist is longer than the answer.
- It scores each section as its heading, a line break, and its text, orders the shortlist by your scores, and returns the best. Ties are broken on the window's position in the file, as everywhere else in the clients. Each hit carries the score as `rerank` (`rerank` in JavaScript too), and `null` or `None` when no reranker ran.
- The relevance floor stays. A reranker orders what the client found relevant; it never decides whether the question was answered, and it is not called when nothing was.

One trap, if you score a cross-encoder yourself: score a one-label model from its raw output. A text-classification pipeline applies a softmax over the labels, and a softmax over one label is 1.0 for every passage, so every passage ties and nothing moves. A sigmoid keeps the order; a softmax over one label does not. `cross_encoder_reranker` asks the library for the raw scores.


## Keeping the two clients in agreement

The repository keeps a small committed compendium in `tests/golden/` and, beside it, a fixed query vector and the ranking both clients must return for it, together with a keyword query, a `#tag` query, a `#tag` no page carries, and a prefix with the suggestions it must produce. The Python suite rebuilds that file, checks it has not drifted, checks its own answers, and then runs the Node suite, which answers from the same file. If a change makes the two clients disagree, those tests fail.

One difference between them cannot be tested away, so both clients work around it. Adding up the same 384 numbers gives slightly different answers depending on the order and the precision you add them in, and the two clients do that differently. Their scores for the same window came out about two hundred-millionths apart. That is far too small to matter on its own, but two near-copies of one page can score closer together than that, and then each client put them in a different order. Both clients now round every score to six decimal places before sorting, which is coarse enough to hide the difference and far finer than anything you would act on. Windows that land on the same rounded score are ordered by their position in the file, which every client agrees on. If you write your own client, do the same.

Run them with:

```
python -m pytest tests/test_search.py tests/test_search_contract.py
node --test clients/js/extractium-client.test.js
```


## Conclusion

You can now search a published index from either language, with your own embedder, and read the sections that come back. To hand the same search to an AI assistant as a tool instead, read [how to connect an MCP client](connect-an-mcp-client.md). To publish an index on a schedule, read [how to run a weekly build](run-a-weekly-build.md). To understand the file itself, read the [container format](../container-format.md).


## Additional Resources

* [Extractium™ README](../../README.md): project overview and quick start.
* [Container Format](../container-format.md): the byte layout both clients read, and the reader checklist they implement.
* [Running a Build](../usage.md): how the file you are searching is produced.
* [How to Deploy](deploy.md): where a published index lives and every way it can be consumed.
* [How to Run a Weekly Build](run-a-weekly-build.md): keeping a published index current.
* [How to Connect an MCP Client](connect-an-mcp-client.md): the two local servers built on these clients.
* [Using a Published Compendium](../using-a-compendium.md): how an AI agent uses the published files and these clients.
* [BAAI/bge-small-en-v1.5 model card](https://huggingface.co/BAAI/bge-small-en-v1.5): the embedding model, including the query prefix the clients apply for you.
* [transformers.js](https://huggingface.co/docs/transformers.js): running the same model in a browser.


[← Back to README](../../README.md)

----

Copyright © 2026 The Regents of the University of Michigan
