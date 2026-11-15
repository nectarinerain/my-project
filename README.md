#### So far, at the Experimental Computational Linguistics Ensemble (ECOLE) Lab, I worked on a research project focusing on extracting numerical expressions (especially proportions and quantities) from natural language text. This program was ran on the Newsela corpus, which consists of educational texts simplified to different grades levels(k-12) by professional editors. The goal was to build a preprocessing pipeline that could support downstream educational text simplification educational technology involving LLM's. 

✅ My Contributions

Hedge Extractor Design:
Implemented logic to detect linguistic hedges surrounding numerical expressions (e.g., almost, around, at least, fewer than), using an index introduced by Dubois (1987) and Crystal (1988).

Span-Based Extraction:
Developed functions to locate numerical expressions and expand their spans based on nearby modifiers, using tokenization and pattern matching.

Regex + Token Approach:
Built _attach_hedge and related helper functions to connect expressions to their modifying context rather than capturing numbers in isolation.

Edge Case Planning:
Began addressing issues like eliminating time/measurement expressions from extraction (e.g., "3pm" or "2 hours") to improve precision.

🛠 Methods & Tools

Python (regex, string span logic)

Custom tokenization utilities

Annotation-driven debugging & iterative testing

🔍 Research Goal

To enhance NLP pipelines by linking numerical claims in text to the degree of certainty or approximation communicated by surrounding language—leveraging linguistic theory and computational methods.

📊 Hedge Analysis: Original vs. Human vs. LLM Simplification

The extraction pipeline was run on 100 Newsela articles in three versions: the original (grade 12), the professional human simplification (grade 4), and a GPT-4o simplification (grade 4). The exported results are in `data/extracted/`.

- `HedgeAnalysis.ipynb`: loads the extracted data (no extraction code) and compares expression volume, proportion types, hedge rates, hedge types, and the most common hedge words across the three versions.
- `HedgePairedTTest.ipynb`: one-sided paired t-tests at the article level (Holm-corrected, with Wilcoxon checks) testing whether human-simplified texts contain more hedges than the LLM-simplified and original texts.
- `data/articles_grade12_v0.csv`: the 100 articles, so articles with zero extracted expressions count as 0.

Key results: human simplifications contain significantly more hedges than LLM simplifications (0.26 vs. 0.09 per article, p = .002). They contain fewer hedges than the originals in raw count, but hedge a significantly larger share of the numbers they keep (p = .003).
