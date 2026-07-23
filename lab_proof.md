# Lab Proof — Chunking Strategies

## Sources
- PDF: ai_hleg_ethics_guidelines_for_trustworthy.pdf (41 pages, 151,582 chars after normalization)
- Podcast: Red_Lines_and_Risks_in_the_AI_Act.m4a (453 segments, 2,986 words, faster-whisper base)

## Query
How does the AI Act define a serious criminal offence for real-time biometric identification?

## Gold evidence (podcast only)
"The act defines it as a crime punishable by at least four years in prison."

## Retrieved evidence — recursive-1000
**chunk_id:** `podcast-recursive1000-7`
**source:** podcast
**score:** 0.1631 (TF-IDF cosine, rank 1 of 234 chunks across both sources)

> It's a huge relief for them. It also bans biometric categorization used to deduce sensitive things like race, political opinions, or sexual orientation. OK, but let's get to the one everyone is actually worried about. Walking down the street, facial recognition, the cameras on the land posts, is real-time remote biometric identification banned or not? It is, mostly banned. The default answer is no for law enforcement in public spaces, but there are three very specific exceptions. There are always exceptions. There are, but they're tight. Police can use it to search for victims like in a kidnapping or trafficking case. OK. They can use it to prevent a specific imminent threat to life, or a terrorist attack, or they can use it to identify a suspect of a serious criminal offense. And who defines serious? Are we talking about a stolen bike here? No, no. The act defines it as a crime punishable by at least four years in prison. So murder, rape, armed robbery, got it.

Verified programmatically: `grounded=True`, `found_at_rank=1`.

## Final output

The AI Act defines a serious criminal offence, for the purposes of the real-time
remote biometric identification exception, as a crime punishable by **at least
four years in prison**.

Supporting sentence, verbatim from `podcast-recursive1000-7`:

> "The act defines it as a crime punishable by at least four years in prison."

No LLM was used to generate this answer. It is read directly from the retrieved
chunk, so the chain from query to output is fully inspectable.

## Trace — grounding across strategies

| strategy | n_chunks | top1_source | top1_score | grounded@3 | found_at_rank | pdf_in_top3 |
|---|---|---|---|---|---|---|
| fixed-500 | 338 | podcast | 0.1558 | False | — | 2 |
| fixed-1000 | 169 | podcast | 0.1472 | True | 1 | 2 |
| fixed-2000 | 85 | pdf | 0.1234 | True | 2 | 2 |
| recursive-500 | 477 | podcast | 0.1606 | False | — | 2 |
| recursive-1000 | 234 | podcast | 0.1631 | True | 1 | 2 |
| recursive-2000 | 117 | pdf | 0.1215 | True | 2 | 2 |

Retrieval is TF-IDF (1–2 grams, English stopwords) + cosine similarity over a
combined index of both sources. `pdf_in_top3` counts hits from the HLEG
document, which contains no AI Act threshold and cannot answer the query.

## Chunk statistics

| corpus | strategy | n | avg | min | max | clean_end % | midword % |
|---|---|---|---|---|---|---|---|
| pdf | Fixed-500 | 304 | 498 | 82 | 500 | 1.3 | 96.4 |
| pdf | Recursive-500 | 446 | 338 | 2 | 499 | 90.1 | 7.4 |
| pdf | Fixed-1000 | 152 | 996 | 582 | 1000 | 0.7 | 95.4 |
| pdf | Recursive-1000 | 223 | 678 | 2 | 999 | 87.9 | 10.8 |
| pdf | Fixed-2000 | 76 | 1994 | 1582 | 2000 | 1.3 | 93.4 |
| pdf | Recursive-2000 | 111 | 1364 | 2 | 1996 | 82.0 | 16.2 |
| pdf | Token-250 | 117 | 1295 | 233 | 1521 | 6.0 | 89.7 |
| pdf | Token-500 | 59 | 2569 | 233 | 2909 | 6.8 | 89.8 |
| podcast | Fixed-500 | 35 | 486 | 28 | 500 | 8.6 | 91.4 |
| podcast | Recursive-500 | 39 | 435 | 217 | 497 | 100.0 | 0.0 |
| podcast | Fixed-1000 | 18 | 945 | 28 | 1000 | 11.1 | 88.9 |
| podcast | Recursive-1000 | 18 | 945 | 686 | 998 | 100.0 | 0.0 |
| podcast | Fixed-2000 | 9 | 1891 | 1028 | 2000 | 11.1 | 88.9 |
| podcast | Recursive-2000 | 9 | 1891 | 1390 | 1993 | 100.0 | 0.0 |
| podcast | Token-250 | 15 | 1135 | 808 | 1277 | 6.7 | 93.3 |
| podcast | Token-500 | 8 | 2128 | 808 | 2412 | 12.5 | 87.5 |

Sizes are characters. `Fixed-*` uses `CharacterTextSplitter(separator="")` for
true fixed-size behaviour; `Recursive-*` uses `keep_separator="end"`.
`clean_end` = chunk terminates on `.?!`; `midword` = terminates on an
alphanumeric character.

See `chunk_distributions.png`.

## Recommendations
### PDF
Claim: Recursive, keep_separator="end", chunk_size=500, applied after whitespace normalization and the <30-char filter.

Evidence:

Three-way comparison at 500 chars: 90.1% clean vs 1.3% (true fixed) vs 66.7% (fixed with \n\n, but max=6706)
midword 7.4% vs 96.4%
Boundary quality degrades with size: 90.1 → 87.9 → 82.0
Normalization alone moved newlines 2,001 → 596 and made sentence separators reachable

Caveat: The gold sentence lives in the podcast, so nothing in the grounding table validates the PDF recommendation for retrieval. It rests on boundary metrics only.

### Podcast
Claim: Recursive, keep_separator="end", chunk_size=1000, overlap 0.

Evidence:

at_risk 12/36 → 3/36 going 500 → 1000
Overlap does nothing: 12 → 15 → 12 across ov 0/100/200, while chunk count rises 39 → 55

Grounding: recursive-1000 grounded at rank 1; recursive-500 failed entirely
Why not larger: at 2000 the PDF takes rank 1 and the podcast drops to rank 2

clean_end was 100% at every size while at_risk moved 6×. Your headline metric was blind to the thing that actually mattered.

## Failure / limitation
The strongest is the recursive-500 case, and the anatomy to walk through:

Chunk 16 ends on the question — "is real-time remote biometric identification banned or not?" — and wins rank 1 at 0.1606

Chunk 17 holds "at least four years in prison" and doesn't make the top 3
The gold sentence was never split (podcast-recursive500-17 contains it whole) — this is a ranking failure, not a chunking failure, which makes it harder to detect

Both chunks are well-formed and clean-ended; no metric in the table flags either
Handing chunk 16 to an LLM yields a fluent, correctly-sourced, on-topic answer with no four-year threshold in it

I believe, queries phrased as questions match chunks that contain questions, and in dialogue the answer is in the next turn. Similarity to the query is not the same as containing the answer.

I'd rather write about pdf_in_top3=2 on every row, that one's also strong and less obvious — two of three retrieved chunks always come from the document that predates the AI Act and cannot answer the query.
